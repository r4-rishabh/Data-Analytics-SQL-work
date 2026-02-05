# 🛒 Zepto SQL Analysis Project

## 📌 Project Overview

This project contains a collection of **SQL queries** performed on a product dataset (`zepto` table).
The goal is to demonstrate **SQL fundamentals, advanced querying, analytics, and data quality checks** using real-world business scenarios.

This repository is ideal for:

* SQL interview preparation
* Data Analyst / Business Analyst portfolios
* Practicing real-world SQL problems

---

## 🗂️ Dataset Description

The dataset represents product-level data with the following columns:

| Column Name            | Description                  |
| ---------------------- | ---------------------------- |
| name                   | Product name                 |
| Category               | Product category             |
| mrp                    | Maximum Retail Price         |
| discountedSellingPrice | Price after discount         |
| discountPercent        | Discount percentage          |
| availableQuantity      | Quantity currently available |
| quantity               | Total quantity               |
| weightInGms            | Product weight               |
| outOfStock             | Stock status (TRUE / FALSE)  |

---

## 🛠️ SQL Concepts Covered

This project covers a wide range of SQL topics:

### 🔹 Basic Queries

* `SELECT`, `WHERE`, `ORDER BY`
* Filtering using `LIKE`, `BETWEEN`, `IN`

### 🔹 Aggregations & Grouping

* `COUNT`, `SUM`, `AVG`, `MAX`, `MIN`
* `GROUP BY`, `HAVING`

### 🔹 Subqueries

* Products above average MRP
* Category-level comparisons

### 🔹 Window Functions

* `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`
* Top N products per category
* Category-wise analysis

### 🔹 Data Validation & Quality Checks

* Identifying data inconsistencies
* Duplicate product detection
* Stock mismatch checks

### 🔹 Advanced SQL

* Views
* Stored Procedures
* Triggers
* Conditional updates

---

## 📊 Sample Queries Included

* Top 3 cheapest products in each category
* Products with discount greater than category average
* Categories with stock value above ₹1,00,000
* Products priced above overall average MRP
* Category-wise cumulative stock
* Automatic stock status update using triggers

---

## 🧩 Database Used

* **MySQL 8+** (window functions & triggers supported)

---

## 🚀 How to Use

1. Create the `zepto_v2` table
2. Insert sample data
3. Run queries individually
4. Explore analytics & insights

---

## 🎯 Learning Outcome

By completing this project, you will gain hands-on experience with:

* Writing optimized SQL queries
* Handling real-world business logic
* Data analysis using SQL
* Interview-level SQL problem solving

---

## 📌 Author

**Rishabh Chawla**
B.Tech CSE | Aspiring Data Analyst

Just tell me 😄
