# 🛒 Superstore Sales Dashboard

![Kaggle Dataset](https://img.shields.io/badge/Superstore-Kaggle-blue?logo=kaggle)
![Power BI](https://img.shields.io/badge/Tool-Power%20BI-blue?logo=powerbi)
![VS Code](https://img.shields.io/badge/Editor-VS%20Code-blue?logo=visualstudiocode)
![Status](https://img.shields.io/badge/Task-Completed-brightgreen)

---

## 📑 Table of Contents

- [📌 Overview](#-overview)
- [📂 Dataset](#-dataset)
- [🎯 Objective](#-objective)
- [🛠 Tools Used](#-tools-used)
- [⚙️ Steps Implemented](#️-steps-implemented)
- [📁 Repository Contents](#-repository-contents)

---

## 📌 Overview

This project is part of **Task 8: Simple Sales Dashboard Design**.  
The goal was to create a clean and interactive dashboard using **Power BI** to analyze Superstore sales data by **time, region, and category**.

---

## 📂 Dataset

- **Source:** [Kaggle – Superstore Sales Dataset](https://www.kaggle.com/datasets/muhammadhasnain1806/superstore-sales)
- **File Used:** `superstore_sales_clean.csv`
- **Size:** ~30,000 rows
- **Key Columns:**
  - Segment, Region, Sub-Category, Group
  - OrderDate, MonthYear, YearMonthNum
  - Sales (USD), Profit (USD), Discount, Quantity
- **Time Period Covered:** Jan 2020 – Jul 2022

---

## 🎯 Objective

1. Show sales trends over time (monthly).
2. Compare regional performance.
3. Highlight category contributions.
4. Provide interactive filtering by Region and Category.
5. Derive business insights for decision-making.

---

## 🛠 Tools Used

- **Power BI Desktop** (for dashboard design & visualization)
- **Power Query** (for data cleaning & preprocessing)
- **GitHub** (for version control & submission)

---

## ⚙️ Steps Implemented

1. **Data Cleaning & Preparation**

   - Converted `Period` → `OrderDate` (date format).
   - Added `MonthYear` (MMM YYYY) and `YearMonthNum` (sorting).
   - Created `Category` from Sub-Category mapping.
   - Verified numeric fields for accuracy.

2. **Dashboard Creation in Power BI**

   - **KPIs:** Total Sales, Total Profit, Profit Margin.
   - **Line Chart:** Sales Trend Over Time.
   - **Bar Chart:** Sales by Region.
   - **Donut Chart:** Sales by Category.
   - **Slicers:** Region & Category for interactivity.

3. **Export & Submission**
   - Dashboard exported as PDF.
   - Repo structured for clarity with data, workbook, and exports.

---

## 📁 Repository Contents

| File / Folder Name                 | Description                                               |
| ---------------------------------- | --------------------------------------------------------- |
| 📄 Superstore Sales Dashboard.pbix | Power BI file containing the complete dashboard           |
| 📄 INSIGHTS.txt                    | Key findings and insights (3–4 points) from the dashboard |
| 📄 superstore_sales.csv            | Raw dataset before cleaning                               |
| 📄 Superstore Sales Dashboard.pdf  | Exported dashboard in PDF format                          |
| 🖼️ dashboard.png                   | Screenshot preview of the dashboard for README            |
| 📝 README.md                       | Project documentation with overview, steps, and preview   |

---

## 📊 Dashboard Preview

![Dashboard Screenshot](/dashboard.png)

---

## 🔑 Key Insights

1. Total Sales = **$2.20M** | Total Profit = **$270.59K** | Profit Margin = **12.31%**.
2. Sales grew from **$0.23M (Jan 2020)** to **$0.49M (Jul 2022)**, showing steady growth.
3. **West Region** leads with **$0.70M sales**, while **South Region** lags at **$0.38M**.
4. **Office Supplies** dominates (35.1% of total sales), followed by Technology and Furniture.

---
