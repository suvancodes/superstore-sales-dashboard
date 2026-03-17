# Superstore Sales Analysis — Project Report

## 1. Project Overview

This project analyzes a retail **Superstore sales dataset** to understand business performance across regions, product categories, and customers. The analysis focuses on identifying key patterns in **sales, profit, discounts, and customer behavior**.

The goal is to simulate a **real-world data analyst workflow**, starting from raw data cleaning in Excel to building an interactive dashboard in Tableau.

---

## 2. Objectives

The main objectives of this project are:

* Analyze **sales performance across regions**
* Identify **top customers contributing to revenue**
* Understand **profitability by product category**
* Analyze **monthly sales trends**
* Detect **loss-making products or categories**
* Explore the relationship between **discounts and profit**

---

## 3. Dataset Information

Dataset: **Global Superstore Dataset**

The dataset contains retail transaction records including customer details, product information, and financial metrics.

### Key Columns Used

| Column        | Description                                         |
| ------------- | --------------------------------------------------- |
| Customer Name | Name of the customer                                |
| Segment       | Customer segment (Consumer, Corporate, Home Office) |
| Country       | Country of the order                                |
| City          | Customer city                                       |
| State         | Customer state                                      |
| Region        | Sales region                                        |
| Category      | Product category                                    |
| Sub-Category  | Product sub-category                                |
| Product Name  | Name of the product                                 |
| Sales         | Revenue generated                                   |
| Quantity      | Number of items sold                                |
| Discount      | Discount applied                                    |
| Profit        | Profit from the transaction                         |

---

## 4. Tools Used

| Tool            | Purpose                                   |
| --------------- | ----------------------------------------- |
| Microsoft Excel | Data cleaning and initial analysis        |
| Tableau         | Data visualization and dashboard creation |

---

## 5. Project Workflow

The project follows a standard **data analysis pipeline**:

```
Raw Dataset
     ↓
Data Cleaning (Excel)
     ↓
Feature Engineering
     ↓
Exploratory Data Analysis
     ↓
Data Export (CSV)
     ↓
Tableau Dashboard
```

---

## 6. Data Cleaning (Excel)

The dataset was cleaned using **Microsoft Excel**.

### Cleaning Steps

1. Removed duplicate records
2. Checked and handled missing values
3. Verified data types for numeric and date columns
4. Removed unnecessary columns (Customer ID, Product ID, Postal Code)
5. Ensured consistent formatting for numerical fields

---

## 7. Feature Engineering

New columns were created to improve analysis:

| New Column | Formula                   | Purpose               |
| ---------- | ------------------------- | --------------------- |
| Year       | `=YEAR(Order Date)`       | Analyze yearly trends |
| Month      | `=TEXT(Order Date,"mmm")` | Monthly sales trends  |

These features allow easier **time-based analysis**.

---

## 8. Exploratory Data Analysis

Several pivot table analyses were performed in Excel.

### 1. Sales by Region

Analyzes which region generates the most revenue.

### 2. Profit by Category

Identifies the most profitable product categories.

### 3. Monthly Sales Trend

Shows how sales change over time.

### 4. Top 10 Customers

Identifies customers contributing the highest revenue.

---

## 9. Tableau Dashboard

An interactive Tableau dashboard was built using the cleaned dataset.

### Dashboard Components

* Sales by Region (Bar Chart)
* Profit by Category (Bar Chart)
* Monthly Sales Trend (Line Chart)
* Top Customers by Sales (Bar Chart)

### Dashboard Features

* Interactive filters
* Clear business visualization
* Easy comparison across categories and regions

---

## 10. Key Insights

Some important insights discovered during the analysis:

* The **West region generates the highest sales**.
* **Technology category produces the highest profit**.
* Certain **Furniture products generate negative profit due to high discounts**.
* Sales tend to **increase toward the end of the year**.

These insights can help businesses make **better pricing and inventory decisions**.

---

## 11. Conclusion

This project demonstrates how raw retail transaction data can be transformed into meaningful business insights using **Excel and Tableau**.

The workflow reflects a typical **data analyst process**, including data cleaning, feature engineering, exploratory analysis, and visualization.

The final dashboard provides a clear view of **sales performance, profitability, and customer contribution**, helping stakeholders make data-driven decisions.

---

## 12. Future Improvements

Possible improvements for this project include:

* Adding **customer segmentation analysis**
* Performing **discount vs profit correlation analysis**
* Building a **predictive sales model**
* Deploying the dashboard online for public access
