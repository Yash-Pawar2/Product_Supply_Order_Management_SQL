<div align="center">

# 📦 Product Supply & Order Management System
### End-to-End SQL Database Project · 5 Relational Tables · 30+ Analytical Queries

[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![SQL](https://img.shields.io/badge/SQL-Queries-orange?style=for-the-badge)]()
[![MySQL Workbench](https://img.shields.io/badge/MySQL%20Workbench-00758F?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/products/workbench/)
[![Tables](https://img.shields.io/badge/Tables-5-blueviolet?style=for-the-badge)]()
[![GitHub last commit](https://img.shields.io/github/last-commit/Yash-Pawar2/product-supply-order-management-sql?style=for-the-badge)](https://github.com/Yash-Pawar2/product-supply-order-management-sql)

> Designing a **normalized MySQL database** that connects suppliers, products, customers, and orders, then using SQL to track inventory, measure sales, automate stock updates, and uncover customer and product insights.

</div>

---

## 📌 Problem Statement

Small and mid-sized businesses often track suppliers, stock, and customer orders across disconnected spreadsheets, which leads to duplicate data, inconsistent prices, and slow reporting. Owners and analysts typically need answers to three questions:

- Which suppliers provide which products, and how much inventory value is tied up in each?
- Which customers and products generate the most revenue?
- How can an order be recorded safely so that order headers, line items, stock, and totals always stay consistent?

This project builds a relational database in MySQL that models the full supply-to-sale flow. It combines schema design, integrity constraints, sample data, analytical queries, views, triggers, and a stored procedure to turn raw records into business insights.

---

## 🗂️ Database Details

| Property | Description |
| :--- | :--- |
| **Database Name** | Product_Supply_System |
| **DBMS** | MySQL 8.0.16+ |
| **Scripts** | `Product_Supply_Order_Management.sql` (core), `Product_Supply_Advanced.sql` (advanced) |
| **Tables** | Supplier, Customer, Product, Orders, OrderDetails |
| **Sample Records** | **18 rows** (3 suppliers, 3 customers, 4 products, 3 orders, 5 order lines) |
| **Computed Columns** | Product.TotalPrice, OrderDetails.LineTotal |
| **Advanced Objects** | 3 views, 2 triggers, 1 stored procedure |

---

## 🎯 Objectives

1. **Database Design:** Model suppliers, customers, products, and orders with primary keys, foreign keys, and a many-to-many link through `OrderDetails`.
2. **Data Integrity:** Enforce business rules using `NOT NULL`, `CHECK`, `UNIQUE`, and generated columns.
3. **Analytical Querying:** Answer inventory, sales, and customer questions using joins, aggregation, subqueries, CTEs, and window functions.
4. **Automation:** Use triggers and a stored procedure to keep stock and order totals consistent.
5. **Transaction Handling:** Place orders safely with `START TRANSACTION`, `COMMIT`, and `ROLLBACK`.

---

## 🧩 Database Design

```mermaid
erDiagram
    SUPPLIER ||--o{ PRODUCT : supplies
    CUSTOMER ||--o{ ORDERS : places
    ORDERS ||--|{ ORDERDETAILS : contains
    PRODUCT ||--o{ ORDERDETAILS : "appears in"

    SUPPLIER {
        int SupplierID PK
        varchar SupplierName
        varchar ContactPerson
        varchar Phone
        varchar Email
        varchar Address
        varchar City
    }
    CUSTOMER {
        int CustomerID PK
        varchar CustomerName
        varchar Phone
        varchar Email
        varchar Address
        varchar City
    }
    PRODUCT {
        int ProductID PK
        varchar ProductName
        int Quantity
        decimal PerUnitPrice
        decimal TotalPrice "generated"
        int SupplierID FK
    }
    ORDERS {
        int OrderID PK
        int CustomerID FK
        date OrderDate
        decimal TotalAmount
    }
    ORDERDETAILS {
        int OrderDetailID PK
        int OrderID FK
        int ProductID FK
        int Quantity
        decimal PerUnitPrice
        decimal LineTotal "generated"
    }
```

### 🔗 Table Overview

| Table | Purpose | Key Columns |
| :--- | :--- | :--- |
| **Supplier** | Companies that supply products | `SupplierID` (PK) |
| **Customer** | People who place orders | `CustomerID` (PK) |
| **Product** | Stocked items linked to a supplier | `ProductID` (PK), `SupplierID` (FK) |
| **Orders** | One row per customer order | `OrderID` (PK), `CustomerID` (FK) |
| **OrderDetails** | Products included in each order | `OrderDetailID` (PK), `OrderID` (FK), `ProductID` (FK) |

**Relationships**
- One supplier supplies many products.
- One customer places many orders.
- One order contains many products, and one product appears in many orders (many-to-many, resolved through `OrderDetails`).

---

## 🛡️ Data Integrity & Design Features

| Feature | Implementation | Benefit |
| :--- | :--- | :--- |
| **Primary & Foreign Keys** | Defined on all five tables | Guarantees valid links between suppliers, products, customers, and orders. |
| **CHECK Constraints** | Stock ≥ 0, price ≥ 0, order quantity > 0 | Blocks negative stock, negative prices, and zero-quantity orders. |
| **UNIQUE (OrderID, ProductID)** | On `OrderDetails` | Prevents the same product appearing twice in one order. |
| **UNIQUE Email** | On `Customer` and `Supplier` | Prevents duplicate contact records. |
| **Generated Columns** | `TotalPrice`, `LineTotal` (STORED) | MySQL calculates totals automatically, so they cannot drift out of sync. |
| **Price Snapshot** | `PerUnitPrice` stored in `OrderDetails` | Past orders keep the price that applied at the time of sale. |
| **Indexes** | On `OrderDate` and `ProductName` | Faster date filtering and product search. |
| **Re-runnable Script** | Drops tables in dependency order | The whole project can be rebuilt with one execution. |

---

## 📈 Key Insights & Business Impact

*Based on the core sample data, before the advanced script's test order is run.*

### 📦 Inventory Overview

| KPI | Value | Insight |
|-----|-------|---------|
| Total Products | **4** | Notebook, Pen, Bag, and Pencil across three suppliers. |
| Total Units in Stock | **500** | Combined stock across all products. |
| Total Inventory Value | **₹31,750** | Sum of `Quantity × PerUnitPrice` for all products. |
| Lowest Stock Product | **Bag (50 units)** | Only product below the 60-unit alert threshold. |

---

### 🏭 Supplier Analysis

| Supplier | Products Supplied | Inventory Value | Insight |
|----------|------------------:|----------------:|---------|
| ABC Suppliers | 2 (Notebook, Pencil) | ₹4,750 | Supplies the most products. |
| XYZ Traders | 1 (Pen) | ₹2,000 | Single-product supplier. |
| Global Products | 1 (Bag) | ₹25,000 | Holds about **79%** of total inventory value through one product. |

**Finding:** Inventory value is concentrated in a single high-priced product. A stock problem with the Bag or its supplier would affect most of the business's inventory value.

---

### 💰 Sales Performance

| KPI | Value | Insight |
|-----|-------|---------|
| Total Orders | **3** | Placed between 1 and 3 October 2026. |
| Total Sales | **₹1,400** | Sum of all order totals. |
| Average Order Value | **₹466.67** | Total sales divided by number of orders. |
| Highest-Value Order | **#302 (₹1,000)** | A single order of 2 Bags accounts for most of the revenue. |

---

### 🛍️ Product Performance

| Product | Units Sold | Revenue | Insight |
|---------|-----------:|--------:|---------|
| Bag | 2 | ₹1,000 | Top revenue earner (about **71%** of sales) despite the lowest unit count. |
| Notebook | 5 | ₹200 | Mid-range revenue from steady demand. |
| Pen | 15 | ₹150 | **Highest volume**, ordered in two separate orders. |
| Pencil | 10 | ₹50 | High volume but the lowest revenue per unit. |

**Finding:** Volume and revenue tell different stories. Pens sell the most units, but Bags drive the revenue.

---

### 👥 Customer Analysis

| Customer | Orders | Total Spending | Insight |
|----------|-------:|---------------:|---------|
| Rahul Shah | 1 | ₹1,000 | Highest spender, about **71%** of total sales. |
| Yash Pawar | 1 | ₹300 | Mixed basket of Notebooks and Pens. |
| Priya Patil | 1 | ₹100 | Small order of Pens and Pencils. |

**Finding:** All customers and suppliers in the sample data are based in **Pune**, so the data represents a single local market.

---

### 🎯 Strategic Impact

- Monitor stock of high-value products like the Bag more closely, since they hold most of the inventory value.
- Promote high-price items to grow revenue faster than pushing low-price, high-volume items.
- Track repeat purchases per customer to identify loyal buyers as order history grows.
- Review supplier dependency, since each product currently has a single supplier.

---

## ⚙️ SQL Workflow

#### 📍 1. Schema Creation (DDL)
* Created the `Product_Supply_System` database and five related tables.
* Applied constraints (`PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `CHECK`, `UNIQUE`) and generated columns.

#### 📍 2. Data Loading (DML)
* Inserted realistic sample records for suppliers, customers, products, orders, and order lines.
* Populated `Orders.TotalAmount` by aggregating `OrderDetails.LineTotal`.

#### 📍 3. Analytical Queries
* 🔗 **Joins:** Products with suppliers, orders with customers, and full order breakdowns across four tables.
* 📊 **Aggregation:** Inventory value, total sales, spending per customer, and units sold per product.
* 🔍 **Filtering & Search:** Low stock, date ranges, and `LIKE` name search.
* 🧹 **Data Quality Checks:** Products never ordered, found with a `LEFT JOIN ... IS NULL` pattern.

#### 📍 4. Advanced SQL
* 🪟 **Window Functions:** `RANK`, running totals, revenue share, and best seller per supplier.
* 🧱 **CTEs & Subqueries:** Customers above average spend, products above average price.
* 👁️ **Views:** Reusable order summary, product sales, and low-stock reports.
* ⚡ **Triggers:** Stock validation before an order line is added, and automatic stock and total updates after.
* 🔁 **Stored Procedure:** `sp_place_order` wraps an order in a transaction with automatic rollback on error.

---

## 🧾 Queries Included

### Core Script

| # | Description |
| :--- | :--- |
| 13–14 | Display all tables and describe their structures |
| 15 | Products with supplier details |
| 16 | Orders with customer details |
| 17 | Full order details (customer, product, quantity, line total) |
| 18 | Total inventory value |
| 19 | Low-stock products (fewer than 10 units) |
| 20 | Most expensive product |
| 21 | Number of products per supplier |
| 22 | Total sales amount |
| 23 | Total spending per customer |
| 24 | Number of orders per customer |
| 25 | Products never ordered |
| 26 | Total quantity sold per product |
| 27 | Search products by name (`LIKE`) |
| 28 | Filter orders by date range |
| 29 | Products sorted by price |
| 30 | Customer count by city |
| 31 | Suppliers that have products |
| 32–33 | Transaction example: add and verify a new order |

### Advanced Script

| Section | Description |
| :--- | :--- |
| A | Unique email constraints and indexes |
| B | Views: `v_order_summary`, `v_product_sales`, `v_low_stock` |
| C | Triggers: stock validation and automatic stock and total updates |
| D | Stored procedure `sp_place_order` with transaction and rollback |
| E1–E3 | `HAVING` and subqueries |
| E4 | `CASE` price bands |
| E5 | CTE for above-average customers |
| E6–E9 | Window functions: rank, running total, revenue share, top product per supplier |
| F | `UPDATE` and `DELETE` examples |
| G | Optional `ON DELETE` rules |

---

## 🚀 Getting Started

### Prerequisites
- MySQL 8.0.16 or later (earlier versions ignore `CHECK` constraints)
- MySQL Workbench, DBeaver, or the MySQL command line

### Run the Project

```bash
# 1. Clone the repository
git clone https://github.com/Yash-Pawar2/product-supply-order-management-sql.git
cd product-supply-order-management-sql

# 2. Run the core script, then the advanced script
mysql -u root -p < Product_Supply_Order_Management.sql
mysql -u root -p < Product_Supply_Advanced.sql
```

```sql
-- 3. Select the database and start querying
USE Product_Supply_System;
```

> **Note:** If MySQL Workbench shows Error 1175 (safe update mode) on the `UPDATE Orders` statement, run `SET SQL_SAFE_UPDATES = 0;` first.
>
> **Note:** The advanced script places a test order (Order 305), which reduces Pen stock and changes the sales totals shown in the insights above.
>
> **Note:** The core script's Step 32 transaction does not reduce stock unless it is run after the triggers exist.

---

## 🔧 Design Notes

- **`Orders.TotalAmount` is derived** from `OrderDetails.LineTotal`. The core script syncs it with an `UPDATE`, and the advanced script keeps it in sync with a trigger.
- **Stock updates are automatic** after the advanced script is installed, and orders exceeding available stock are rejected.
- **Generated columns** are `STORED`, so MySQL calculates them and they cannot be inserted manually.
- **Orders contain one product per procedure call.** `sp_place_order` handles single-product orders; multi-product orders can be added with extra `OrderDetails` inserts.

---

## 🔮 Future Improvements

- Multi-product order procedure
- Purchase orders to restock from suppliers
- `ON DELETE` rules applied by default
- Order status tracking (pending, shipped, delivered)
- Dashboard in Power BI or Tableau

---

## 🧰 Tools & Technologies Used

| Tool | Purpose |
| :--- | :--- |
| **MySQL 8.0** | Relational database and SQL execution |
| **MySQL Workbench** | Query development and ER modelling |
| **Mermaid** | ER diagram rendered directly on GitHub |
| **GitHub** | Version control and project documentation |

---

## 📁 Repository Structure

```
product-supply-order-management-sql/
├── Product_Supply_Order_Management.sql
├── Product_Supply_Advanced.sql
└── README.md
```

---

## 👤 Author

**Yash Pawar**
