# 📚 Online Bookstore SQL Analysis | PostgreSQL

## 📌 Project Overview
This project focuses on analyzing an Online Bookstore database using PostgreSQL. It involves creating relational database tables, importing datasets from CSV files, and writing basic and advanced SQL queries to extract meaningful business insights.

The project explores book inventory, customer information, order transactions, revenue generation, and customer purchasing behavior.

## 🛠️ Tools & Technologies
- PostgreSQL
- pgAdmin 4
- SQL
- CSV Files

## 🗄️ Database Structure
The database consists of three relational tables:

**1. Books**
- Book_ID
- Title
- Author
- Genre
- Published_Year
- Price
- Stock

**2. Customers**
- Customer_ID
- Name
- Email
- Phone
- City
- Country

**3. Orders**
- Order_ID
- Customer_ID
- Book_ID
- Order_Date
- Quantity
- Total_Amount

## 🎯 Project Objectives
- Create and manage relational database tables.
- Import CSV datasets into PostgreSQL.
- Retrieve and filter records using SQL queries.
- Analyze book inventory and sales performance.
- Identify customer purchasing patterns.
- Calculate total revenue and remaining stock.
- Extract meaningful insights using advanced SQL queries.

## 💻 SQL Concepts Used
### Basic SQL
- SELECT
- WHERE
- ORDER BY
- DISTINCT
- LIMIT
- BETWEEN
- Aggregate Functions

### Advanced SQL
- INNER JOIN
- LEFT JOIN
- GROUP BY
- HAVING
- COUNT()
- SUM()
- AVG()
- COALESCE()

## 📊 Analysis Performed
- Retrieved books based on genre and publication year.
- Identified customers from specific countries.
- Filtered orders based on dates and order amounts.
- Calculated total book stock and revenue.
- Identified the most expensive book and the book with the lowest stock.
- Analyzed total books sold by genre and author.
- Identified customers who placed multiple orders.
- Found the most frequently ordered book.
- Identified the customer with the highest total spending.
- Calculated remaining stock after fulfilling orders.

## 📸 Project Screenshots

### Database Tables

**Books Table**
![Books Table](Books.png)

**Customers Table**
![Customers Table](Customers.png)

**Orders Table**
![Orders Table](Orders.png)

### SQL Query Results

**Basic SQL Queries**
![Basic SQL Queries](Basic_query.png)

**Advanced SQL Queries**
![Advanced SQL Queries](Advanced_query.png)

## 📁 Project Files

| File Name | Description |
|---|---|
| `Online_Bookstore_SQL_Analysis.sql` | SQL script containing table creation and analysis queries |
| `Books.csv` | Books dataset |
| `Customers.csv` | Customers dataset |
| `Orders.csv` | Orders dataset |
| `Books.png` | Books table screenshot |
| `Customers.png` | Customers table screenshot |
| `Orders.png` | Orders table screenshot |
| `Basic_query.png` | Basic SQL query results |
| `Advanced_query.png` | Advanced SQL query results |

## ▶️ How to Run the Project

1. Download or clone this repository.
2. Open pgAdmin 4 and create a database named `OnlineBookstore`.
3. Open the SQL project file in the Query Tool.
4. Execute the table creation statements.
5. Import the CSV datasets into their respective tables using pgAdmin's **Import/Export Data** option.
6. Execute the basic and advanced SQL queries to explore the data.

**Note:** CSV files should be imported individually into their respective tables using pgAdmin. The SQL script includes instructions for the import process instead of using computer-specific file paths.

## 👨‍💻 Author

**Mohammad Anas**

Aspiring Data Analyst | Excel | SQL | Power BI
