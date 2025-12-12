# SQL Project: DataTransformer Database

This project contains SQL scripts to create and manage a sample database
named **DataTransformer**.\
It includes tables for `Customers`, `Orders`, and `Employees`, along
with example queries and data.

------------------------------------------------------------------------

## 📌 Database Structure

### 1. **Customers Table**

Stores customer information. - `CustomerID` (PK) - `FirstName` -
`LastName` - `Email` - `RegistrationDate`

### 2. **Orders Table**

Stores order information linked to customers. - `OrderID` (PK) -
`CustomerID` (FK) - `OrderDate` - `TotalAmount`

### 3. **Employees Table**

Stores employee details. - `EmployeeID` (PK) - `FirstName` -
`LastName` - `Department` - `HireDate` - `Salary`

------------------------------------------------------------------------

## 📥 Inserted Sample Data

### Customers

Two sample customers added.

### Orders

Two sample orders added linked to customers.

### Employees

Two sample employees added.

------------------------------------------------------------------------

## 🔍 Included SQL Queries

### Joins

-   INNER JOIN between Customers & Orders\
-   LEFT JOIN\
-   RIGHT JOIN\
-   FULL OUTER JOIN (via UNION)

### Subqueries

-   Fetch employees with salary above average.

### Date Functions

-   Extract year/month\
-   Date difference\
-   Date formatting

### String Functions

-   CONCAT\
-   REPLACE\
-   UPPER/LOWER\
-   TRIM

### Window Functions

-   SUM OVER (Running total)
-   RANK OVER (Ranking orders)

### CASE Expressions

-   Discount logic for orders\
-   Salary category for employees

------------------------------------------------------------------------

## 📂 How to Use

1.  Run the script in **MySQL**, **MariaDB**, or any SQL environment.
2.  Ensure you create or select the database first.
3.  Execute the table creation queries.
4.  Insert the sample data.
5.  Run provided SELECT queries to understand operations.

------------------------------------------------------------------------

## 📧 Author

Automatically generated README based on your SQL file.
