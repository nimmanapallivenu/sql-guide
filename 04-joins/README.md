# SQL Joins

## Table of Contents
1. [Introduction to Joins](#introduction-to-joins)
2. [INNER JOIN](#inner-join)
3. [LEFT JOIN (LEFT OUTER JOIN)](#left-join-left-outer-join)
4. [RIGHT JOIN (RIGHT OUTER JOIN)](#right-join-right-outer-join)
5. [FULL OUTER JOIN](#full-outer-join)
6. [CROSS JOIN](#cross-join)
7. [SELF JOIN](#self-join)
8. [Multiple Joins](#multiple-joins)
9. [Join Performance](#join-performance)
10. [Best Practices](#best-practices)

---

## Introduction to Joins

**Joins** are used to combine rows from two or more tables based on a related column between them.

### Visual Representation of Joins

```
┌─────────────────────────────────────────────────────────────┐
│                      JOIN TYPES                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  INNER JOIN       →  Returns matching rows from both tables │
│  LEFT JOIN        →  All from left + matching from right    │
│  RIGHT JOIN       →  All from right + matching from left    │
│  FULL OUTER JOIN  →  All rows from both tables              │
│  CROSS JOIN       →  Cartesian product of both tables       │
│  SELF JOIN        →  Table joined with itself               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Venn Diagram Representation

```
INNER JOIN              LEFT JOIN               RIGHT JOIN
   A ∩ B                 A ∪ (A ∩ B)            (A ∩ B) ∪ B
  ┌───┐                 ┌───┐                   ┌───┐
  │ A │ B               │ A │ B                 │ A │ B
  │ ██│█│               │███│█│                 │ █│███│
  │ ██│█│               │███│█│                 │ █│███│
  └───┘                 └───┘                   └───┘

FULL OUTER JOIN         CROSS JOIN              SELF JOIN
   A ∪ B                A × B                   A × A
  ┌───┐                 ┌───┐                   ┌───┐
  │ A │ B               │ A │ B                 │ A │ A
  │███│███│             │███│███│               │███│███│
  │███│███│             │███│███│               │███│███│
  └───┘                 └───┘                   └───┘
```

### Sample Tables for Examples

```sql
-- Customers table
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(50),
    city VARCHAR(50),
    country VARCHAR(50)
);

INSERT INTO customers VALUES
(1, 'John Doe', 'New York', 'USA'),
(2, 'Jane Smith', 'Los Angeles', 'USA'),
(3, 'Bob Johnson', 'Chicago', 'USA'),
(4, 'Alice Williams', 'Houston', 'USA'),
(5, 'Charlie Brown', 'Phoenix', 'USA');

-- Orders table
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE,
    amount DECIMAL(10,2),
    status VARCHAR(20)
);

INSERT INTO orders VALUES
(101, 1, '2024-01-15', 150.00, 'completed'),
(102, 1, '2024-02-20', 200.00, 'completed'),
(103, 2, '2024-01-18', 75.50, 'completed'),
(104, 3, '2024-03-10', 300.00, 'pending'),
(105, NULL, '2024-03-15', 50.00, 'completed'),  -- Order without customer
(106, 6, '2024-03-20', 125.00, 'completed');    -- Customer doesn't exist

-- Products table
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    category VARCHAR(50),
    price DECIMAL(10,2)
);

INSERT INTO products VALUES
(1, 'Laptop', 'Electronics', 999.99),
(2, 'Mouse', 'Electronics', 25.99),
(3, 'Desk', 'Furniture', 299.99),
(4, 'Chair', 'Furniture', 199.99),
(5, 'Monitor', 'Electronics', 349.99);

-- Order_Details table
CREATE TABLE order_details (
    order_detail_id INT PRIMARY KEY,
    order_id INT,
    product_id INT,
    quantity INT,
    unit_price DECIMAL(10,2)
);

INSERT INTO order_details VALUES
(1, 101, 1, 1, 999.99),
(2, 101, 2, 2, 25.99),
(3, 102, 3, 1, 299.99),
(4, 103, 2, 1, 25.99),
(5, 104, 4, 2, 199.99);
```

---

## INNER JOIN

**INNER JOIN** returns only the rows that have matching values in both tables.

### Visual Representation

```
Table A          Table B          Result
┌─────┐          ┌─────┐          ┌─────┐
│  1  │          │  2  │          │ 1,2 │
│  2  │──────────│  3  │──────────│ 2,3 │
│  3  │          │  4  │          │ 3,4 │
│  4  │          └─────┘          └─────┘
└─────┘
Only matching rows (2,3) are returned
```

### Basic Syntax

```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;

-- Alternative syntax (implicit join)
SELECT columns
FROM table1, table2
WHERE table1.column = table2.column;
```

### Example 1: Basic INNER JOIN

```sql
-- Get customers and their orders
SELECT 
    c.customer_id,
    c.name,
    c.city,
    o.order_id,
    o.order_date,
    o.amount
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
ORDER BY c.customer_id, o.order_date;

-- Result: Only customers who have orders
/*
customer_id | name          | city        | order_id | order_date | amount
------------|---------------|-------------|----------|------------|--------
1           | John Doe      | New York    | 101      | 2024-01-15 | 150.00
1           | John Doe      | New York    | 102      | 2024-02-20 | 200.00
2           | Jane Smith    | Los Angeles | 103      | 2024-01-18 | 75.50
3           | Bob Johnson   | Chicago     | 104      | 2024-03-10 | 300.00
*/
-- Note: Alice Williams (4) and Charlie Brown (5) excluded (no orders)
-- Note: Orders 105 and 106 excluded (no valid customer)
```

### Example 2: INNER JOIN with WHERE Clause

```sql
-- Get customers from New York with their orders
SELECT 
    c.name,
    c.city,
    o.order_id,
    o.amount
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
WHERE c.city = 'New York';

-- Get completed orders over $100
SELECT 
    c.name,
    o.order_id,
    o.amount,
    o.status
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
WHERE o.amount > 100 AND o.status = 'completed';
```

### Example 3: INNER JOIN with Aggregate Functions

```sql
-- Count orders and total spent per customer
SELECT 
    c.customer_id,
    c.name,
    COUNT(o.order_id) AS order_count,
    SUM(o.amount) AS total_spent,
    AVG(o.amount) AS avg_order_value,
    MIN(o.amount) AS smallest_order,
    MAX(o.amount) AS largest_order
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
HAVING SUM(o.amount) > 100
ORDER BY total_spent DESC;

/*
customer_id | name        | order_count | total_spent | avg_order_value
------------|-------------|-------------|-------------|----------------
1           | John Doe    | 2           | 350.00      | 175.00
3           | Bob Johnson | 1           | 300.00      | 300.00
*/
```

### Example 4: INNER JOIN with USING Clause

```sql
-- When join columns have the same name, use USING
SELECT 
    c.name,
    o.order_id,
    o.amount
FROM customers c
INNER JOIN orders o USING (customer_id);

-- Equivalent to:
SELECT 
    c.name,
    o.order_id,
    o.amount
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;
```

### Example 5: Three Table INNER JOIN

```sql
-- Get customer, order, and product details
SELECT 
    c.name AS customer_name,
    o.order_id,
    o.order_date,
    p.product_name,
    od.quantity,
    od.unit_price,
    (od.quantity * od.unit_price) AS line_total
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
INNER JOIN order_details od ON o.order_id = od.order_id
INNER JOIN products p ON od.product_id = p.product_id
ORDER BY o.order_id, p.product_name;
```

---

## LEFT JOIN (LEFT OUTER JOIN)

**LEFT JOIN** returns all rows from the left table and matching rows from the right table. If no match, NULL values are returned for right table columns.

### Visual Representation

```
Table A          Table B          Result
┌─────┐          ┌─────┐          ┌─────────┐
│  1  │          │  2  │          │ 1, NULL │
│  2  │──────────│  3  │──────────│ 2, 2    │
│  3  │          │  4  │          │ 3, 3    │
│  4  │          └─────┘          │ 4, NULL │
└─────┘                           └─────────┘
All rows from A, matching from B
```

### Basic Syntax

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;

-- Alternative syntax
SELECT columns
FROM table1
LEFT OUTER JOIN table2
ON table1.column = table2.column;
```

### Example 1: Basic LEFT JOIN

```sql
-- Get all customers and their orders (if any)
SELECT 
    c.customer_id,
    c.name,
    c.city,
    o.order_id,
    o.order_date,
    o.amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
ORDER BY c.customer_id;

/*
customer_id | name            | city        | order_id | order_date | amount
------------|-----------------|-------------|----------|------------|--------
1           | John Doe        | New York    | 101      | 2024-01-15 | 150.00
1           | John Doe        | New York    | 102      | 2024-02-20 | 200.00
2           | Jane Smith      | Los Angeles | 103      | 2024-01-18 | 75.50
3           | Bob Johnson     | Chicago     | 104      | 2024-03-10 | 300.00
4           | Alice Williams  | Houston     | NULL     | NULL       | NULL
5           | Charlie Brown   | Phoenix     | NULL     | NULL       | NULL
*/
-- All customers shown, even those without orders
```

### Example 2: Find Customers Without Orders

```sql
-- Customers who haven't placed any orders
SELECT 
    c.customer_id,
    c.name,
    c.city
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;

/*
customer_id | name            | city
------------|-----------------|----------
4           | Alice Williams  | Houston
5           | Charlie Brown   | Phoenix
*/
```

### Example 3: LEFT JOIN with Aggregates

```sql
-- All customers with order statistics (0 for those without orders)
SELECT 
    c.customer_id,
    c.name,
    COUNT(o.order_id) AS order_count,
    COALESCE(SUM(o.amount), 0) AS total_spent,
    COALESCE(AVG(o.amount), 0) AS avg_order_value
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
ORDER BY total_spent DESC;

/*
customer_id | name            | order_count | total_spent | avg_order_value
------------|-----------------|-------------|-------------|----------------
1           | John Doe        | 2           | 350.00      | 175.00
3           | Bob Johnson     | 1           | 300.00      | 300.00
2           | Jane Smith      | 1           | 75.50       | 75.50
4           | Alice Williams  | 0           | 0.00        | 0.00
5           | Charlie Brown   | 0           | 0.00        | 0.00
*/
```

### Example 4: LEFT JOIN with Multiple Conditions

```sql
-- Customers and their completed orders only
SELECT 
    c.customer_id,
    c.name,
    o.order_id,
    o.amount,
    o.status
FROM customers c
LEFT JOIN orders o 
    ON c.customer_id = o.customer_id 
    AND o.status = 'completed'
ORDER BY c.customer_id;

-- This shows all customers, but only completed orders
```

---

## RIGHT JOIN (RIGHT OUTER JOIN)

**RIGHT JOIN** returns all rows from the right table and matching rows from the left table. If no match, NULL values are returned for left table columns.

### Visual Representation

```
Table A          Table B          Result
┌─────┐          ┌─────┐          ┌─────────┐
│  1  │          │  2  │          │ 2, 2    │
│  2  │──────────│  3  │──────────│ 3, 3    │
│  3  │          │  4  │          │ NULL, 4 │
└─────┘          │  5  │          │ NULL, 5 │
                 └─────┘          └─────────┘
All rows from B, matching from A
```

### Basic Syntax

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;

-- Alternative syntax
SELECT columns
FROM table1
RIGHT OUTER JOIN table2
ON table1.column = table2.column;
```

### Example 1: Basic RIGHT JOIN

```sql
-- Get all orders and their customers (if any)
SELECT 
    c.customer_id,
    c.name,
    o.order_id,
    o.order_date,
    o.amount
FROM customers c
RIGHT JOIN orders o ON c.customer_id = o.customer_id
ORDER BY o.order_id;

/*
customer_id | name        | order_id | order_date | amount
------------|-------------|----------|------------|--------
1           | John Doe    | 101      | 2024-01-15 | 150.00
1           | John Doe    | 102      | 2024-02-20 | 200.00
2           | Jane Smith  | 103      | 2024-01-18 | 75.50
3           | Bob Johnson | 104      | 2024-03-10 | 300.00
NULL        | NULL        | 105      | 2024-03-15 | 50.00
NULL        | NULL        | 106      | 2024-03-20 | 125.00
*/
-- All orders shown, even those without valid customers
```

### Example 2: Find Orders Without Customers

```sql
-- Orders that don't have a valid customer
SELECT 
    o.order_id,
    o.order_date,
    o.amount,
    o.customer_id AS invalid_customer_id
FROM customers c
RIGHT JOIN orders o ON c.customer_id = o.customer_id
WHERE c.customer_id IS NULL;

/*
order_id | order_date | amount | invalid_customer_id
---------|------------|--------|--------------------
105      | 2024-03-15 | 50.00  | NULL
106      | 2024-03-20 | 125.00 | 6
*/
```

### Example 3: RIGHT JOIN vs LEFT JOIN

```sql
-- These two queries are equivalent:

-- RIGHT JOIN
SELECT c.name, o.order_id
FROM customers c
RIGHT JOIN orders o ON c.customer_id = o.customer_id;

-- LEFT JOIN (reversed tables)
SELECT c.name, o.order_id
FROM orders o
LEFT JOIN customers c ON o.customer_id = c.customer_id;

-- Both return all orders with customer info (if available)
```

---

## FULL OUTER JOIN

**FULL OUTER JOIN** returns all rows when there is a match in either left or right table. Returns NULL for non-matching rows from both sides.

### Visual Representation

```
Table A          Table B          Result
┌─────┐          ┌─────┐          ┌─────────┐
│  1  │          │  2  │          │ 1, NULL │
│  2  │──────────│  3  │──────────│ 2, 2    │
│  3  │          │  4  │          │ 3, 3    │
│  4  │          │  5  │          │ 4, NULL │
└─────┘          └─────┘          │ NULL, 4 │
                                  │ NULL, 5 │
                                  └─────────┘
All rows from both tables
```

### Basic Syntax

```sql
-- PostgreSQL, Oracle, SQL Server
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;

-- MySQL doesn't support FULL OUTER JOIN directly
-- Use UNION of LEFT and RIGHT joins
SELECT columns FROM table1 LEFT JOIN table2 ON condition
UNION
SELECT columns FROM table1 RIGHT JOIN table2 ON condition;
```

### Example 1: Basic FULL OUTER JOIN

```sql
-- PostgreSQL/SQL Server/Oracle
SELECT 
    c.customer_id,
    c.name,
    o.order_id,
    o.amount
FROM customers c
FULL OUTER JOIN orders o ON c.customer_id = o.customer_id
ORDER BY c.customer_id, o.order_id;

/*
customer_id | name            | order_id | amount
------------|-----------------|----------|--------
1           | John Doe        | 101      | 150.00
1           | John Doe        | 102      | 200.00
2           | Jane Smith      | 103      | 75.50
3           | Bob Johnson     | 104      | 300.00
4           | Alice Williams  | NULL     | NULL
5           | Charlie Brown   | NULL     | NULL
NULL        | NULL            | 105      | 50.00
NULL        | NULL            | 106      | 125.00
*/
-- Shows all customers AND all orders
```

### Example 2: FULL OUTER JOIN in MySQL

```sql
-- MySQL workaround using UNION
SELECT 
    c.customer_id,
    c.name,
    o.order_id,
    o.amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id

UNION

SELECT 
    c.customer_id,
    c.name,
    o.order_id,
    o.amount
FROM customers c
RIGHT JOIN orders o ON c.customer_id = o.customer_id
WHERE c.customer_id IS NULL;
```

### Example 3: Find Unmatched Records

```sql
-- Find customers without orders OR orders without customers
SELECT 
    c.customer_id,
    c.name,
    o.order_id,
    o.amount
FROM customers c
FULL OUTER JOIN orders o ON c.customer_id = o.customer_id
WHERE c.customer_id IS NULL OR o.order_id IS NULL;

/*
customer_id | name            | order_id | amount
------------|-----------------|----------|--------
4           | Alice Williams  | NULL     | NULL
5           | Charlie Brown   | NULL     | NULL
NULL        | NULL            | 105      | 50.00
NULL        | NULL            | 106      | 125.00
*/
```

---

## CROSS JOIN

**CROSS JOIN** returns the Cartesian product of both tables (every row from table1 combined with every row from table2).

### Visual Representation

```
Table A (2 rows)    Table B (3 rows)    Result (2 × 3 = 6 rows)
┌─────┐             ┌─────┐             ┌─────────┐
│  A1 │             │  B1 │             │ A1, B1  │
│  A2 │      ×      │  B2 │      =      │ A1, B2  │
└─────┘             │  B3 │             │ A1, B3  │
                    └─────┘             │ A2, B1  │
                                        │ A2, B2  │
                                        │ A2, B3  │
                                        └─────────┘
```

### Basic Syntax

```sql
SELECT columns
FROM table1
CROSS JOIN table2;

-- Alternative syntax (implicit)
SELECT columns
FROM table1, table2;
```

### Example 1: Basic CROSS JOIN

```sql
-- Create all possible combinations of customers and products
SELECT 
    c.name AS customer_name,
    p.product_name,
    p.price
FROM customers c
CROSS JOIN products p
ORDER BY c.name, p.product_name;

-- If customers has 5 rows and products has 5 rows,
-- result will have 5 × 5 = 25 rows
```

### Example 2: CROSS JOIN with WHERE

```sql
-- Generate all possible customer-product combinations
-- but filter for specific category
SELECT 
    c.name,
    p.product_name,
    p.category,
    p.price
FROM customers c
CROSS JOIN products p
WHERE p.category = 'Electronics'
ORDER BY c.name;
```

### Example 3: Practical Use - Generate Date Ranges

```sql
-- Create a numbers table
CREATE TEMPORARY TABLE numbers (n INT);
INSERT INTO numbers VALUES (0),(1),(2),(3),(4),(5),(6);

-- Generate dates for the next 7 days
SELECT 
    DATE_ADD(CURDATE(), INTERVAL n.n DAY) AS date
FROM numbers n
ORDER BY date;

-- Generate all combinations of dates and customers
SELECT 
    c.name,
    DATE_ADD(CURDATE(), INTERVAL n.n DAY) AS date
FROM customers c
CROSS JOIN numbers n
ORDER BY c.name, date;
```

### Example 4: Size Combinations

```sql
-- Product sizes
CREATE TEMPORARY TABLE sizes (size VARCHAR(10));
INSERT INTO sizes VALUES ('Small'), ('Medium'), ('Large'), ('XL');

-- Product colors
CREATE TEMPORARY TABLE colors (color VARCHAR(20));
INSERT INTO colors VALUES ('Red'), ('Blue'), ('Green'), ('Black');

-- Generate all size-color combinations
SELECT 
    s.size,
    c.color,
    CONCAT(s.size, ' - ', c.color) AS variant
FROM sizes s
CROSS JOIN colors c
ORDER BY s.size, c.color;

/*
size   | color | variant
-------|-------|----------------
Small  | Black | Small - Black
Small  | Blue  | Small - Blue
Small  | Green | Small - Green
Small  | Red   | Small - Red
Medium | Black | Medium - Black
...
*/
```

---

## SELF JOIN

**SELF JOIN** is a join where a table is joined with itself. Useful for hierarchical data or comparing rows within the same table.

### Basic Syntax

```sql
SELECT columns
FROM table1 t1
INNER JOIN table1 t2
ON t1.column = t2.column;
```

### Example 1: Employee-Manager Relationship

```sql
-- Create employees table with manager reference
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(50),
    manager_id INT,
    department VARCHAR(50),
    salary DECIMAL(10,2)
);

INSERT INTO employees VALUES
(1, 'John CEO', NULL, 'Executive', 150000),
(2, 'Jane Manager', 1, 'Sales', 80000),
(3, 'Bob Manager', 1, 'IT', 85000),
(4, 'Alice Employee', 2, 'Sales', 50000),
(5, 'Charlie Employee', 2, 'Sales', 48000),
(6, 'David Employee', 3, 'IT', 55000),
(7, 'Eve Employee', 3, 'IT', 52000);

-- Get employees with their managers
SELECT 
    e.employee_id,
    e.name AS employee_name,
    e.department,
    m.name AS manager_name,
    m.department AS manager_department
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id
ORDER BY e.employee_id;

/*
employee_id | employee_name    | department | manager_name  | manager_department
------------|------------------|------------|---------------|-------------------
1           | John CEO         | Executive  | NULL          | NULL
2           | Jane Manager     | Sales      | John CEO      | Executive
3           | Bob Manager      | IT         | John CEO      | Executive
4           | Alice Employee   | Sales      | Jane Manager  | Sales
5           | Charlie Employee | Sales      | Jane Manager  | Sales
6           | David Employee   | IT         | Bob Manager   | IT
7           | Eve Employee     | IT         | Bob Manager   | IT
*/
```

### Example 2: Find Employees in Same Department

```sql
-- Find pairs of employees in the same department
SELECT 
    e1.name AS employee1,
    e2.name AS employee2,
    e1.department
FROM employees e1
INNER JOIN employees e2 
    ON e1.department = e2.department 
    AND e1.employee_id < e2.employee_id  -- Avoid duplicates
ORDER BY e1.department, e1.name;

/*
employee1        | employee2        | department
-----------------|------------------|------------
Alice Employee   | Charlie Employee | Sales
Alice Employee   | Jane Manager     | Sales
Charlie Employee | Jane Manager     | Sales
Bob Manager      | David Employee   | IT
Bob Manager      | Eve Employee     | IT
David Employee   | Eve Employee     | IT
*/
```

### Example 3: Compare Salaries

```sql
-- Find employees earning more than their manager
SELECT 
    e.name AS employee_name,
    e.salary AS employee_salary,
    m.name AS manager_name,
    m.salary AS manager_salary,
    (e.salary - m.salary) AS salary_difference
FROM employees e
INNER JOIN employees m ON e.manager_id = m.employee_id
WHERE e.salary > m.salary;
```

### Example 4: Hierarchical Query (Organization Chart)

```sql
-- Show organizational hierarchy (up to 3 levels)
SELECT 
    e1.name AS level1_employee,
    e2.name AS level2_manager,
    e3.name AS level3_executive
FROM employees e1
LEFT JOIN employees e2 ON e1.manager_id = e2.employee_id
LEFT JOIN employees e3 ON e2.manager_id = e3.employee_id
ORDER BY e3.name, e2.name, e1.name;
```

### Example 5: Find Customers in Same City

```sql
-- Find pairs of customers from the same city
SELECT 
    c1.name AS customer1,
    c2.name AS customer2,
    c1.city
FROM customers c1
INNER JOIN customers c2 
    ON c1.city = c2.city 
    AND c1.customer_id < c2.customer_id
ORDER BY c1.city, c1.name;
```

---

## Multiple Joins

### Example 1: Four Table Join

```sql
-- Complete order information with customer, product, and category details
SELECT 
    c.name AS customer_name,
    c.city,
    o.order_id,
    o.order_date,
    p.product_name,
    p.category,
    od.quantity,
    od.unit_price,
    (od.quantity * od.unit_price) AS line_total
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
INNER JOIN order_details od ON o.order_id = od.order_id
INNER JOIN products p ON od.product_id = p.product_id
ORDER BY o.order_id, p.product_name;
```

### Example 2: Mix of JOIN Types

```sql
-- All customers with their orders and products (if any)
SELECT 
    c.customer_id,
    c.name AS customer_name,
    o.order_id,
    o.order_date,
    p.product_name,
    od.quantity
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN order_details od ON o.order_id = od.order_id
LEFT JOIN products p ON od.product_id = p.product_id
ORDER BY c.customer_id, o.order_id;
```

### Example 3: Complex Business Query

```sql
-- Customer purchase summary with product categories
SELECT 
    c.customer_id,
    c.name,
    c.city,
    COUNT(DISTINCT o.order_id) AS total_orders,
    COUNT(DISTINCT p.category) AS categories_purchased,
    SUM(od.quantity * od.unit_price) AS total_spent,
    GROUP_CONCAT(DISTINCT p.category) AS categories
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
LEFT JOIN order_details od ON o.order_id = od.order_id
LEFT JOIN products p ON od.product_id = p.product_id
GROUP BY c.customer_id, c.name, c.city
ORDER BY total_spent DESC;
```

---

## Join Performance

### Performance Considerations

```
┌─────────────────────────────────────────────────────────────┐
│              JOIN PERFORMANCE FACTORS                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Indexes on join columns (most important)                │
│  2. Join order (smaller tables first)                       │
│  3. Filter early (WHERE before JOIN when possible)          │
│  4. Avoid CROSS JOIN unless necessary                       │
│  5. Use appropriate join type                               │
│  6. Consider denormalization for frequent joins             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Example 1: Index on Join Columns

```sql
-- Create indexes on foreign key columns
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_order_details_order_id ON order_details(order_id);
CREATE INDEX idx_order_details_product_id ON order_details(product_id);

-- Now joins will be much faster
SELECT c.name, o.order_id, p.product_name
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
INNER JOIN order_details od ON o.order_id = od.order_id
INNER JOIN products p ON od.product_id = p.product_id;
```

### Example 2: Filter Early

```sql
-- ❌ BAD: Filter after join (processes all rows first)
SELECT c.name, o.order_id, o.amount
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_date >= '2024-01-01';

-- ✅ BETTER: Filter in subquery (reduces rows before join)
SELECT c.name, o.order_id, o.amount
FROM customers c
INNER JOIN (
    SELECT * FROM orders 
    WHERE order_date >= '2024-01-01'
) o ON c.customer_id = o.customer_id;
```

### Example 3: Analyze Query Performance

```sql
-- MySQL: Use EXPLAIN
EXPLAIN SELECT c.name, o.order_id
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;

-- Look for:
-- - type: Should be 'ref' or 'eq_ref' (good), not 'ALL' (bad)
-- - key: Should show index being used
-- - rows: Fewer is better

-- SQL Server: Show execution plan
SET SHOWPLAN_TEXT ON;
GO
SELECT c.name, o.order_id
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;
GO

-- PostgreSQL: Use EXPLAIN ANALYZE
EXPLAIN ANALYZE
SELECT c.name, o.order_id
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;
```

---

## Best Practices

### 1. Always Use Table Aliases

```sql
-- ✅ GOOD: Clear aliases
SELECT 
    c.name,
    o.order_id,
    p.product_name
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
INNER JOIN order_details od ON o.order_id = od.order_id
INNER JOIN products p ON od.product_id = p.product_id;

-- ❌ BAD: No aliases (hard to read)
SELECT 
    customers.name,
    orders.order_id,
    products.product_name
FROM customers
INNER JOIN orders ON customers.customer_id = orders.customer_id
INNER JOIN order_details ON orders.order_id = order_details.order_id
INNER JOIN products ON order_details.product_id = products.product_id;
```

### 2. Be Explicit with JOIN Types

```sql
-- ✅ GOOD: Explicit INNER JOIN
SELECT c.name, o.order_id
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;

-- ❌ BAD: Implicit join (old style, less clear)
SELECT c.name, o.order_id
FROM customers c, orders o
WHERE c.customer_id = o.customer_id;
```

### 3. Use Appropriate JOIN Type

```sql
-- ✅ GOOD: LEFT JOIN when you want all customers
SELECT c.name, COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name;

-- ❌ BAD: INNER JOIN excludes customers without orders
SELECT c.name, COUNT(o.order_id) AS order_count
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name;
```

### 4. Index Foreign Key Columns

```sql
-- ✅ GOOD: Create indexes on join columns
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_order_details_order_id ON order_details(order_id);
CREATE INDEX idx_order_details_product_id ON order_details(product_id);
```

### 5. Avoid Unnecessary Joins

```sql
-- ❌ BAD: Joining tables not needed in result
SELECT c.name, o.order_id
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
INNER JOIN order_details od ON o.order_id = od.order_id  -- Not needed!
WHERE o.order_date > '2024-01-01';

-- ✅ GOOD: Only join necessary tables
SELECT c.name, o.order_id
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_date > '2024-01-01';
```

### 6. Use USING When Possible

```sql
-- ✅ GOOD: USING clause when column names match
SELECT c.name, o.order_id
FROM customers c
INNER JOIN orders o USING (customer_id);

-- Equivalent to:
SELECT c.name, o.order_id
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;
```

### 7. Handle NULLs in Outer Joins

```sql
-- ✅ GOOD: Use COALESCE for NULL handling
SELECT 
    c.name,
    COALESCE(COUNT(o.order_id), 0) AS order_count,
    COALESCE(SUM(o.amount), 0) AS total_spent
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name;
```

### 8. Document Complex Joins

```sql
-- ✅ GOOD: Well-documented complex query
-- Purpose: Get customer purchase summary with product category breakdown
-- Returns: All customers with their order statistics by category
SELECT 
    c.customer_id,
    c.name,
    p.category,
    COUNT(DISTINCT o.order_id) AS orders_in_category,
    SUM(od.quantity * od.unit_price) AS category_total
FROM customers c
    -- Get all orders for each customer
    LEFT JOIN orders o ON c.customer_id = o.customer_id
    -- Get order line items
    LEFT JOIN order_details od ON o.order_id = od.order_id
    -- Get product information for category
    LEFT JOIN products p ON od.product_id = p.product_id
WHERE o.order_date >= DATE_SUB(CURDATE(), INTERVAL 1 YEAR)
GROUP BY c.customer_id, c.name, p.category
HAVING category_total > 100
ORDER BY c.name, category_total DESC;
```

---

## Summary

This section covered:
- ✅ INNER JOIN - matching rows only
- ✅ LEFT JOIN - all from left table
- ✅ RIGHT JOIN - all from right table
- ✅ FULL OUTER JOIN - all from both tables
- ✅ CROSS JOIN - Cartesian product
- ✅ SELF JOIN - table joined with itself
- ✅ Multiple joins and complex queries
- ✅ Performance optimization
- ✅ Best practices

**Next:** [Subqueries](../05-subqueries/README.md)

---

[← Back to Constraints](../03-constraints/README.md) | [Main](../README.md) | [Next: Subqueries →](../05-subqueries/README.md)