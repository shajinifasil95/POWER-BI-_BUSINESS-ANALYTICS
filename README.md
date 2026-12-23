# 📊 Business Sales Performance Analysis & Decision Dashboard

## Maincrafts Technology – Business Analytics Internship | Task 1

## 📌 Project Overview

This project focuses on analysing the Sample Superstore sales dataset to evaluate business performance and identify meaningful insights related to sales, profit, product categories, regional performance and customer segments.

The project uses **Microsoft Excel and Power BI** to transform raw sales data into meaningful business insights through data cleaning, analysis, visualisation and interactive dashboards.

## 🎯 Project Objectives

- Analyse overall sales and profitability.
- Identify high-performing and low-performing regions.
- Evaluate sales across different product categories.
- Understand customer segment performance.
- Identify top-performing products.
- Analyse monthly sales trends.
- Develop data-driven business recommendations.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning, transformation and analysis |
| Pivot Tables | Summarising sales and profit |
| Pivot Charts | Visualising business performance |
| Slicers | Interactive filtering |
| Power BI | Interactive dashboard development |
| DAX | KPI calculations and business measures |
| GitHub | Project documentation and portfolio presentation |

## 📂 Dataset Description

**Dataset:** Sample Superstore

The dataset contains sales transaction information, including:

- Order ID
- Order Date
- Ship Date
- Region
- Category
- Sub-Category
- Product Name
- Customer Segment
- Sales
- Profit
- Quantity
- Discount

The dataset was prepared and cleaned before analysis.

## 🔄 Project Workflow

### 1. Data Cleaning & Preparation – Excel

- Removed unnecessary columns.
- Checked for duplicate records.
- Reviewed missing values.
- Corrected date and numerical data formats.
- Prepared calculated columns for analysis.

### 2. Exploratory Data Analysis – Excel

- Created Pivot Tables.
- Analysed sales by region and category.
- Identified top-performing products.
- Evaluated monthly sales trends.
- Created interactive Pivot Charts and slicers.

### 3. Power BI Dashboard Development

Created interactive dashboards to present key business metrics and performance insights.

**Key Performance Indicators:**
- Total Sales
- Total Profit
- Total Orders
- Total Quantity
- Profit Margin

**Dashboard Visualisations:**
- Regional Sales Performance
- Sales by Product Category
- Top Products by Sales
- Sales by Customer Segment
- Monthly Sales Trend
- Interactive Year-Month, Category and Region slicers

### 4. DAX Measures

```dax
Total Sales = SUM('cleaned sales store'[Sales])

Total Profit = SUM('cleaned sales store'[Profit])

Total Quantity = SUM('cleaned sales store'[Quantity])

Total Orders =
DISTINCTCOUNT('cleaned sales store'[Order ID])

Profit Margin =
DIVIDE([Total Profit], [Total Sales], 0)
```

## 📈 Key Business Insights

- Total sales reached approximately 2.30 million.
- Total profit was approximately 286.40K.
- Profit margin was approximately 12%.
- The West region recorded the highest regional sales.
- The Consumer segment contributed the largest share of sales.
- November showed the strongest monthly sales performance in the dashboard.

*Figures are rounded dashboard values.*

## 💡 Business Recommendations

1. Strengthen sales strategies in regions with lower sales performance.
2. Focus on customer retention and promotional campaigns for the Consumer segment.
3. Maintain inventory availability for high-performing products.
4. Monitor discounts and profitability to improve profit margins.
5. Use monthly sales trends to plan inventory and marketing campaigns.

## 📁 Project Structure

```text
Maincrafts-Business-Sales-Performance-Analysis/
│
├── README.md
│
├── Dataset/
│   └── Sample_Superstore.xlsx
│
├── Excel/
│   └── Maincrafts_Business_Analytics.xlsx
│
├── PowerBI/
│   └── Maincrafts_Business_Analytics.pbix
│
├── Report/
│   └── Business_Sales_Insights_Report.png
```

## 🏁 Project Outcome

Successfully developed an Excel-based sales analysis and interactive Power BI dashboard to understand business performance, identify sales trends and generate actionable recommendations.

This project demonstrates practical skills in data cleaning, exploratory data analysis, KPI development, data visualisation and business intelligence.

project done by

**Shajini Fasil**

Aspiring Data Analyst 

**Project:** Maincrafts Technology – Business Analytics Task 1

**Tools:** Excel | Power BI | DAX | GitHub

---

