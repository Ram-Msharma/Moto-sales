# 🚀 Moto Sales & Performance Dashboard – Power BI Project

## 📌 Overview
This Power BI project provides an interactive dashboard to analyze Moto’s sales performance, customer behavior, revenue growth, and product distribution. The dashboard enables business stakeholders to make data-driven decisions using clear KPIs and visual insights.

## 🎯 Business Problem
The company lacked a centralized analytical system to track sales, products, and customer behavior. Manual methods such as spreadsheets made it difficult to:

- Compare monthly/quarterly performance  
- Identify top-selling products  
- Understand regional sales trends  
- Monitor total revenue and profit  
- Predict future sales patterns  

This Power BI dashboard solves these challenges by providing an automated and visually rich reporting system.

## 🎯 Project Objectives
- Build a **fully interactive Power BI dashboard**  
- Track KPIs like **Sales, Revenue, Profit, and Quantity Sold**  
- Identify **top-performing regions, products, and customer segments**  
- Improve forecasting and business planning  
- Provide easy-to-understand visuals for decision makers  

## 🛠️ Tech Stack / Tools Used
| Tool / Technology | Purpose |
|------------------|---------|
| **Power BI Desktop** | Dashboard creation, visualizations |
| **Power Query** | Data cleaning & preprocessing |
| **DAX (Data Analysis Expressions)** | Calculated measures & KPIs |
| **Excel / CSV Files** | Raw data source |
| **Power BI Service (Optional)** | Publishing & sharing reports |

## 📊 Key KPIs & Insights
The dashboard highlights:

- ⭐ **Total Sales**
- ⭐ **Total Revenue**
- ⭐ **Total Quantity Sold**
- ⭐ **Average Order Value (AOV)**
- ⭐ **Top Selling Products**
- ⭐ **Region-wise Sales Performance**
- ⭐ **Monthly & Yearly Sales Trends**
- ⭐ **Customer Segmentation**

These KPIs help the management understand overall business health.

## 🧩 Data Model (Star Schema)
The data model consists of:

### **Fact Table**
- Sales transactions (sales, revenue, quantity, product ID, customer ID, region ID)

### **Dimension Tables**
- Product Details  
- Customer Details  
- Region / Store  
- Date Table (Calendar)  

Relationships: **One-to-Many (1:*), Bi-directional filtering where required**

## 🧼 Data Cleaning & Transformation (Power Query)
Steps performed:

- Removed duplicates  
- Fixed incorrect data types  
- Split/Merged required columns  
- Filled missing values  
- Standardized region & product names  
- Created a complete **Date Table**  
- Renamed columns for clarity  

## 📈 Dashboard Features
The Power BI dashboard includes:

- 📉 **Line Charts** – Monthly/Yearly sales trends  
- 📊 **Bar & Column Charts** – Region/Product analysis  
- 📦 **Top Products Visuals**  
- 🧭 **Map Visual** – Geographic sales distribution  
- 🎛️ **Slicers** – Product, Region, Year, Customer filters  
- ⭐ **KPI Cards** – Sales, Revenue, Profit  
- 🔎 Interactive visuals with drill-through  

---

## ▶️ How to Use This Project
1. Download the `.pbit` or `.pbix` file from the repository  
2. Open it in **Power BI Desktop**  
3. Connect or refresh the dataset  
4. Interact with the dashboard using slicers  
5. Optionally publish on **Power BI Service** for sharing  

