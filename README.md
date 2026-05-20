# 🍽️ Zomato Data Warehouse & BI Project using SSAS, SSRS and Power BI

## 📌 Overview

This project demonstrates the implementation of a complete **Data Warehousing and Business Intelligence (DWBI)** solution for analyzing customer ordering behavior in a food delivery platform similar to Zomato.

The project includes:

- Data Warehouse Design
- Star Schema Modeling
- SSAS Cube Development
- OLAP Operations
- Power BI Reporting & Visualization

The system was developed using Microsoft SQL Server technologies to support analytical reporting and business intelligence operations.

---

# 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft SQL Server | Database Management |
| SSAS | OLAP Cube Development |
| Power BI | Data Visualization & Reporting |
| SQL | Data Processing & Queries |
| Star Schema | Dimensional Modeling |
| Git & GitHub | Version Control |

---

# 📂 Dataset Information

## Dataset
Zomato Cart Add-On Sessions Dataset

## Source
https://www.kaggle.com/datasets/abdullahsafwan333/zomato-cart-add-on-sessions-dataset

## Description

The dataset contains simulated food delivery sessions representing customer ordering behavior across major Indian cities including:

- Mumbai
- Bengaluru
- Hyderabad
- Chennai

The dataset includes:

- User profiles
- Restaurant details
- Cart information
- Order sessions
- Recommendation data
- Environmental conditions
- Add-on purchasing behavior

---

# 🎯 Project Objectives

- Design a dimensional data warehouse
- Implement a Star Schema architecture
- Develop SSAS multidimensional cubes
- Perform OLAP operations
- Create interactive Power BI dashboards
- Analyze customer ordering behavior
- Generate business insights from transactional data

---

# 🏗️ Data Warehouse Architecture

## Architecture Flow

```text
Source Systems → Data Warehouse → SSAS Cube → Power BI Reports
```

---

# ⭐ Star Schema Design

## Fact Table

### Fact_Order_Session

The central fact table stores measurable transactional data including:

- Final Order Value
- Actual Added Addon Count
- Actual Added Addon Value
- Delivery Time
- Session Engagement Score
- Recommendation Metrics
- Transaction Processing Time

---

# 📊 Dimension Tables

- Dim_User
- Dim_Restaurant
- Dim_Date
- Dim_Cart
- Dim_Addon
- Dim_Environment

---

# 📈 SSAS Cube Implementation

The OLAP cube was developed using SQL Server Analysis Services (SSAS).

## Cube Features

- Multidimensional cube structure
- Measures and dimensions
- Hierarchies
- Aggregations
- Analytical querying support

## Implemented Hierarchy

### Date Hierarchy

```text
Year → Month → Day
```

---

# 🔍 OLAP Operations Demonstrated

## ✅ Roll-Up
Aggregated data from:
- Day level → Month level
- Month level → Year level

## ✅ Drill-Down
Navigated from:
- Year → Month → Day

## ✅ Slice
Filtered cube data using:
- Restaurant City

## ✅ Dice
Filtered data using multiple dimensions:
- Restaurant City
- Month
- Restaurant Type

## ✅ Pivot
Changed data orientation by swapping:
- Rows and Columns dimensions

---

# 📉 Power BI Reports

Developed interactive Power BI dashboards connected to the SSAS cube using Live Connection.

## 📌 Matrix Reports
- Sales by Restaurant City & Year
- Sales by User City & Month
- Restaurant Revenue Analysis

## 📌 Drill-Down Reports
Hierarchical analysis using:
- Year → Month → Day

## 📌 Drill-Through Reports
Detailed analysis by:
- Restaurant Name
- Restaurant City

## 📌 Interactive Visualizations
Includes:
- Pie Charts
- Bar Charts
- Line Charts
- Slicers
- Cascading Filters

---


# ▶️ How to Run the Project

## Step 1 — Restore Database
Restore the SQL Server database using provided scripts.

## Step 2 — Deploy SSAS Cube
- Open SSAS project in Visual Studio
- Configure server connection
- Deploy the cube

## Step 3 — Open Power BI Reports
- Open Power BI Desktop
- Connect to SSAS using Live Connection
- Load the DWBI cube

---

# 📚 Academic Information

## Module
IT3021 – Data Warehousing & Business Intelligence

## Institution
Sri Lanka Institute of Information Technology (SLIIT)

## Faculty
Faculty of Computing

---

# 👩‍💻 Author

**Dulshini W.G.S.**

---

# 📜 License

This project was developed for academic and educational purposes only.

---

# ⭐ Key Highlights

✔ Data Warehouse Design  
✔ Star Schema Modeling  
✔ SSAS Cube Development  
✔ OLAP Operations  
✔ Power BI Dashboards  
✔ Drill-Down & Drill-Through Reports  
✔ Interactive Business Intelligence Reports  

---

