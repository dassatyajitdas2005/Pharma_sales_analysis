# Pharma Sales Performance Dashboard

An interactive Power BI dashboard designed to analyze pharmaceutical sales performance, product categories, territory-wise sales, monthly trends, and Medical Representative (MR) performance.

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Analysis Period](https://img.shields.io/badge/Period-Jan--Jun%202026-2563EB)
![Project Type](https://img.shields.io/badge/Project-Data%20Analytics-0F766E)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## Project Overview

The **Pharma Sales Performance Dashboard** is a business intelligence project developed using Microsoft Power BI.

The project focuses on analyzing pharmaceutical sales data to understand business performance across different products, categories, territories, and Medical Representatives.

It transforms raw sales records into meaningful visual insights through interactive charts, KPI cards, filters, and performance tables.

The dashboard helps users understand sales distribution, identify high-performing territories, monitor monthly sales trends, and evaluate individual MR contributions.

## Project Objectives

- Analyze overall pharmaceutical sales performance.
- Monitor total sales, units sold, and order volume.
- Compare sales across different product categories.
- Identify top-performing sales territories.
- Track monthly sales trends and fluctuations.
- Evaluate Medical Representative performance.
- Present business data through interactive visualizations.

## Dashboard Preview

![Pharma Sales Performance Dashboard](<img width="1512" height="838" alt="pharma-sales-dashboard1" src="https://github.com/user-attachments/assets/37728a87-9bf1-46a6-aac7-01af72fb2cfc" />
)

## Key Performance Indicators (KPIs)

The dashboard highlights four major business metrics.

| KPI | Value | Description |
|---|---:|---|
| Total Sales | 1,297,220 | Total revenue generated |
| Total Units | 16,339 | Total units sold |
| Total Orders | 100 | Total number of orders |
| Average Order Value | 12,972.20 | Average sales value per order |

### KPI Calculations

- **Total Sales:** SUM(Sales_Amount)
- **Total Units:** SUM(Units_Sold)
- **Total Orders:** COUNT(Order_ID)
- **Average Order Value:** Total Sales / Total Orders

## Dashboard Features

### 1. Sales by Category

A doughnut chart represents the contribution of six pharmaceutical product categories.

Categories:
- Diabetes
- Cardiac
- Respiratory
- Pain Relief
- Vitamins
- Gastro

This visualization helps compare category-wise sales contributions.

### 2. Sales by Territory

A horizontal bar chart compares sales performance across five territories.

Territories:
- Pune
- Mumbai
- Delhi
- Kolkata
- Chennai

This analysis helps identify stronger sales territories and compare regional performance.

### 3. Monthly Sales Trend

A line chart displays monthly sales performance from January to June 2026.

It helps identify:
- Monthly sales fluctuations.
- High-performing months.
- Sales growth and decline patterns.
- Overall sales movement.

### 4. Medical Representative Performance

A detailed table compares individual Medical Representatives based on:

- MR Name
- Total Sales
- Total Units
- Total Orders

This section helps evaluate individual sales contributions and compare team performance.

### 5. Interactive Filters

The dashboard includes two interactive slicers:

- **Product:** Filter sales data by individual products.
- **Territory:** Filter performance by sales territory.

These filters allow users to explore specific business segments dynamically.

---

## Dataset Overview

The project uses a pharmaceutical sales dataset containing 100 order records covering January to June 2026.

### Dataset Columns

| Column | Description |
|---|---|
| Order_ID | Unique order identification |
| Date | Order transaction date |
| Territory | Sales territory |
| MR_Name | Medical Representative name |
| Product | Pharmaceutical product name |
| Category | Product category |
| Units_Sold | Number of units sold |
| Unit_Price | Price per unit |
| Sales_Amount | Total sales amount |

### Product Information

| Product | Category | Unit Price |
|---|---|---:|
| Diabex M | Diabetes | 85 |
| Cardiozen 10 | Cardiac | 120 |
| Respiclear | Respiratory | 95 |
| Painoff Plus | Pain Relief | 60 |
| Vitaboost | Vitamins | 45 |
| Gastrocalm | Gastro | 75 |

### Dataset Summary

| Parameter | Details |
|---|---|
| Total Records | 100 |
| Analysis Period | January – June 2026 |
| Territories | 5 |
| Product Categories | 6 |
| Products | 6 |
| Medical Representatives | 10 |
| Data Format | CSV |

*Note: Currency is not explicitly specified in the source dataset.*

---

## Business Insights

Based on the current dashboard:

- Total sales reached approximately 1.30 million.
- A total of 16,339 units were sold across 100 orders.
- Pune appears as the leading territory in the displayed sales comparison.
- Diabetes and Cardiac are the two largest category contributors in the displayed chart.
- Monthly sales show fluctuations, with a noticeable decline in February followed by recovery in March and April.
- MR performance analysis provides a comparison of individual sales contributions.

These observations describe the displayed dashboard and do not establish the reasons behind sales changes.

## Tools & Technologies

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data preparation and transformation |
| DAX | Business calculations and KPI measures |
| CSV | Dataset storage |
| GitHub | Project hosting and version control |

## Repository Structure

```text
Pharma-Sales-Performance-Dashboard/
│
├── README.md
│
├── Pharma Sales Data.pbix
│
├── Dataset/
│   └── pharma_sales_data.csv
│
└── Screenshots/
    └── pharma-sales-dashboard.png
```

*Folder and file names can be adjusted to match the actual repository.*

## How to Use This Project

1. Clone or download this repository.
2. Install Microsoft Power BI Desktop.
3. Open the `.pbix` file.
4. If required, update the CSV data source location.
5. Refresh the dataset.
6. Explore the dashboard using the Product and Territory filters.

**Note:** GitHub does not directly display interactive Power BI reports. Download the PBIX file and open it in Power BI Desktop to explore the dashboard.

## Business Applications

This dashboard demonstrates how business intelligence can support:

- Pharmaceutical sales monitoring.
- Product category analysis.
- Territory performance evaluation.
- Medical Representative performance tracking.
- Monthly sales reporting.
- Data-driven business decisions.

## Future Improvements

Potential enhancements for future versions:

- Sales target vs. actual performance.
- Profit and profit margin analysis.
- Product-wise sales ranking.
- MR performance ranking.
- Territory-wise monthly comparisons.
- Advanced drill-through reports.
- Yearly and quarterly sales analysis.
- Automated data refresh.

## Author

**Satyajit Das**

Power BI | Data Analytics | Business Intelligence

This project represents my learning journey in data analytics and business intelligence, with a particular interest in applying data-driven solutions to the pharmaceutical industry.

---

## Disclaimer

This project is developed for educational, learning, and portfolio demonstration purposes.

The analysis is based on the dataset included in this repository and should not be considered a source of clinical, medical, regulatory, or investment decisions.

---
