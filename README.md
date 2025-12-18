# Sales-Order-Analysis-Coffee-Shop
☕ Coffee Shop Sales Performance Dashboard
📌 Project Overview

The Coffee Shop Sales Performance Dashboard is a Power BI–based data analytics project designed to analyze and visualize coffee shop sales data. The project transforms raw transactional data into meaningful insights using interactive dashboards, helping to understand sales trends, product performance, and store-level contributions.

This dashboard is developed as part of a Continuous Assessment (CA) and demonstrates the practical application of Business Intelligence concepts using Power BI.

🎯 Objectives

Analyze overall coffee shop sales performance

Identify top-performing product categories and products

Compare sales performance across store locations

Analyze monthly and time-based sales trends

Provide an interactive dashboard using slicers, maps, and advanced visuals

Support data-driven decision-making

📂 Dataset Description

The dataset used in this project is Coffee Shop Sales Dataset, containing transactional sales records.

Key Columns:

transaction_id

transaction_date

transaction_time

store_location

product_category

product_type

unit_price

transaction_qty

📌 Note:
Total sales were not directly available and were calculated using:
Sales = unit_price × transaction_qty

🛠 Tools & Technologies Used

Power BI Desktop – Dashboard creation and visualization

Power Query Editor – Data cleaning and transformation

DAX (Data Analysis Expressions) – Calculated columns and measures

Microsoft Excel – Dataset source

🔄 Data Preparation

Corrected data types (date, time, numeric fields)

Removed duplicate records

Created calculated columns (Sales, Month, Hour)

Created DAX measures:

Total Sales

Total Orders

Total Quantity

Average Order Value

📊 Dashboard Features

KPI Cards (Total Sales, Orders, Quantity, Avg Order Value)

Bar & Column Charts (Category-wise & Store-wise sales)

Line Chart (Monthly sales trends)

Treemap (Product category → Product type contribution)

Pie Chart (Quantity distribution)

Map Visualization (Location-wise sales)

Funnel Chart (Orders → Quantity → Sales)

Interactive slicers and navigation buttons

🔍 Key Insights

Coffee category contributes the highest revenue

Sales are evenly distributed across store locations

Monthly sales show a steady upward trend

Few products contribute the majority of sales

Quantity sold does not always correlate with revenue
