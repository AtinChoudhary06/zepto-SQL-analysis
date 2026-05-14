# 🛒 Zepto Product Data Analysis — SQL Project

> An end-to-end SQL project analyzing Zepto's product catalog to uncover pricing patterns, inventory health, and category-level business insights.

---

## 📌 Project Overview

Zepto is a fast-growing Indian quick-commerce platform delivering groceries and essentials in under 10 minutes. This project performs a full exploratory data analysis (EDA) on Zepto's product SKU data using **PostgreSQL** — covering data cleaning, pricing analysis, discount strategy, inventory management, and revenue estimation.

This project simulates the kind of work a **Data Analyst** would do at an e-commerce or quick-commerce company to support business decisions around pricing, stocking, and category performance.

---

## 📂 Dataset

| Property | Details |
|---|---|
| File | `zepto_v2.csv` |
| Rows | 3,732 product SKUs |
| Columns | 9 |
| Categories | 14 |

### Columns Description

| Column | Type | Description |
|---|---|---|
| `sku_id` | INTEGER | Unique product identifier (Primary Key) |
| `category` | VARCHAR | Product category (e.g. Beverages, Dairy) |
| `name` | VARCHAR | Product name |
| `mrp` | NUMERIC | Maximum Retail Price (original in paise, cleaned to ₹) |
| `discountPercent` | NUMERIC | Discount offered (%) |
| `discountedSellingPrice` | NUMERIC | Final selling price after discount |
| `weightInGms` | INTEGER | Product weight in grams |
| `availableQuantity` | INTEGER | Units available in inventory |
| `outOfStock` | BOOLEAN | Whether the product is currently out of stock |

---

## 🔧 Tools & Technologies

- **Database**: PostgreSQL
- **Language**: SQL
- **Concepts Used**: DDL, DML, Aggregations, CASE statements, Filtering, Subqueries, Data Cleaning

---

## 🧹 Data Cleaning Steps

Before analysis, the raw data required the following cleaning:

1. **Removed null value records** — checked all critical columns for missing data
2. **Deleted zero-price products** — removed SKUs where `mrp = 0` as they were invalid entries
3. **Currency conversion** — prices were stored in **paise** (Indian cents); converted to **₹ (Rupees)** by dividing by 100
4. **Duplicate name check** — identified products listed under multiple SKUs

---

## 📊 Business Questions Answered

### 💰 Pricing & Discounts
- **Q1.** What are the top 10 best-value products based on discount percentage?
- **Q4.** Which premium products (MRP > ₹500) have very low discounts (< 10%)?
- **Q5.** Which 5 categories offer the highest average discount to customers?

### 📦 Inventory & Stock
- **Q2.** Which high-value products (MRP > ₹300) are currently out of stock?
- **Q7.** How can products be grouped by weight into Low / Medium / Bulk categories?
- **Q8.** What is the total inventory weight held per category?

### 📈 Revenue & Business Insights
- **Q3.** What is the estimated revenue potential per category?
- **Q6.** Which products offer the best price-per-gram value (for products above 100g)?

---

## 💡 Key Findings

- 📉 **453 out of 3,732 SKUs** (~12%) are currently out of stock — representing potential lost revenue
- 🏷️ **Cooking Essentials** and **Munchies** are the largest categories with 514 SKUs each
- 💸 Several high-MRP products have very low discount rates, indicating premium pricing strategy
- ⚖️ Price-per-gram analysis reveals significant value differences within the same category
- 🧺 **Fruits & Vegetables** and **Meats, Fish & Eggs** are the smallest categories — possibly due to perishability constraints

---

## 📁 Project Structure

```
zepto-sql-analysis/
│
├── zepto.sql          # All SQL queries: table creation, data cleaning, analysis
├── zepto_v2.csv       # Raw dataset (3,732 product SKUs)
└── README.md          # Project documentation
```

---

## 🚀 How to Run

1. Install [PostgreSQL](https://www.postgresql.org/download/)
2. Create a new database:
   ```sql
   CREATE DATABASE zepto_analysis;
   ```
3. Import the CSV data into the `zepto` table using pgAdmin or psql
4. Open and run `zepto.sql` — it includes table creation, cleaning, and all analysis queries

---

## 🙋 About Me

I'm an aspiring Data Analyst with a passion for turning raw data into business insights. This project was built to practice real-world SQL skills on e-commerce data.

📬 Connect with me on  | 🌐 [Portfolio](#) | 💻 [GitHub](https://github.com/AtinChoudhary06)

