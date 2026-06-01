# Data Manipulation Language (DML)

## Table of Contents
1. [Introduction to DML](#introduction-to-dml)
2. [INSERT Operations](#insert-operations)
3. [SELECT Queries](#select-queries)
4. [UPDATE Operations](#update-operations)
5. [DELETE Operations](#delete-operations)
6. [MERGE Operations](#merge-operations)
7. [Best Practices](#best-practices)

---

## Introduction to DML

**DML (Data Manipulation Language)** is used to retrieve, insert, update, and delete data in database tables.

```
┌─────────────────────────────────────────────────────────┐
│                    DML OPERATIONS                        │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  INSERT  →  Add new records to table                    │
│  SELECT  →  Retrieve data from table                    │
│  UPDATE  →  Modify existing records                     │
│  DELETE  →  Remove records from table                   │
│  MERGE   →  Insert, update, or delete based on condition│
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## INSERT Operations

### Basic INSERT Syntax

```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
```

### Example 1: Insert Single Row

```sql
-- Insert with all columns specified
INSERT INTO customers (first_name, last_name, email, phone, registration_date)
VALUES ('John', 'Doe', 'john.doe@email.com', '555-0100', '2024-01-15');

-- Insert with auto-increment ID (omit ID column)
INSERT INTO customers (first_name, last_name, email)
VALUES ('Jane', 'Smith', 'jane.smith@email.com');

-- Insert with default values
INSERT INTO customers (first_name, last_name, email, is_active)
VALUES ('Bob', 'Johnson', 'bob.j@email.com', DEFAULT);
```

### Example 2: Insert Multiple Rows

```sql
-- Insert multiple rows in single statement
INSERT INTO customers (first_name, last_name, email, phone)
VALUES 
    ('Alice', 'Williams', 'alice.w@email.com', '555-0101'),
    ('Charlie', 'Brown', 'charlie.b@email.com', '555-0102'),
    ('Diana', 'Davis', 'diana.d@email.com', '555-0103'),
    ('Edward', 'Miller', 'edward.m@email.com', '555-0104');
```

### Example 3: Insert from SELECT

```sql
-- Copy data from one table to another
INSERT INTO customers_archive (customer_id, first_name, last_name, email)
SELECT customer_id, first_name, last_name, email
FROM customers
WHERE registration_date < '2020-01-01';

-- Insert with calculations
INSERT INTO monthly_sales_summary (month, year, total_sales, order_count)
SELECT 
    MONTH(order_date) as month,
    YEAR(order_date) as year,
    SUM(total_amount) as total_sales,
    COUNT(*) as order_count
FROM orders
WHERE YEAR(order_date) = 2024
GROUP BY YEAR(order_date), MONTH(order_date);
```

### Example 4: Insert with Subquery

```sql
-- Insert based on complex query
INSERT INTO high_value_customers (customer_id, total_spent, order_count)
SELECT 
    c.customer_id,
    SUM(o.total_amount) as total_spent,
    COUNT(o.order_id) as order_count
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id
HAVING SUM(o.total_amount) > 10000;
```

### Example 5: INSERT IGNORE (MySQL)

```sql
-- Skip rows that would cause duplicate key errors
INSERT IGNORE INTO customers (email, first_name, last_name)
VALUES 
    ('existing@email.com', 'John', 'Doe'),  -- Skipped if email exists
    ('new@email.com', 'Jane', 'Smith');     -- Inserted if email is new
```

### Example 6: INSERT ON DUPLICATE KEY UPDATE (MySQL)

```sql
-- Insert or update if duplicate key exists
INSERT INTO product_inventory (product_id, quantity, last_updated)
VALUES (101, 50, NOW())
ON DUPLICATE KEY UPDATE 
    quantity = quantity + VALUES(quantity),
    last_updated = NOW();
```

### Example 7: UPSERT (PostgreSQL)

```sql
-- Insert or update using ON CONFLICT
INSERT INTO customers (email, first_name, last_name, phone)
VALUES ('john.doe@email.com', 'John', 'Doe', '555-0100')
ON CONFLICT (email) 
DO UPDATE SET 
    first_name = EXCLUDED.first_name,
    last_name = EXCLUDED.last_name,
    phone = EXCLUDED.phone,
    updated_at = CURRENT_TIMESTAMP;
```

### Example 8: INSERT with RETURNING (PostgreSQL)

```sql
-- Insert and return the inserted row
INSERT INTO customers (first_name, last_name, email)
VALUES ('Alice', 'Johnson', 'alice.j@email.com')
RETURNING customer_id, first_name, last_name, registration_date;
```

### Example 9: Bulk Insert from File

```sql
-- MySQL: Load data from CSV file
LOAD DATA INFILE '/path/to/customers.csv'
INTO TABLE customers
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS
(first_name, last_name, email, phone);

-- SQL Server: Bulk insert
BULK INSERT customers
FROM 'C:\data\customers.csv'
WITH (
    FIELDTERMINATOR = ',',
    ROWTERMINATOR = '\n',
    FIRSTROW = 2
);

-- PostgreSQL: Copy from file
COPY customers(first_name, last_name, email, phone)
FROM '/path/to/customers.csv'
DELIMITER ','
CSV HEADER;
```

---

## SELECT Queries

### Basic SELECT Syntax

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition
ORDER BY column
LIMIT number;
```

### Example 1: Basic SELECT

```sql
-- Select all columns
SELECT * FROM customers;

-- Select specific columns
SELECT first_name, last_name, email FROM customers;

-- Select with alias
SELECT 
    first_name AS 'First Name',
    last_name AS 'Last Name',
    email AS 'Email Address'
FROM customers;

-- Select distinct values
SELECT DISTINCT city FROM customers;

-- Select with calculation
SELECT 
    product_name,
    price,
    price * 0.9 AS discounted_price,
    price * 0.1 AS discount_amount
FROM products;
```

### Example 2: WHERE Clause

```sql
-- Simple condition
SELECT * FROM customers
WHERE city = 'New York';

-- Multiple conditions with AND
SELECT * FROM customers
WHERE city = 'New York' AND is_active = TRUE;

-- Multiple conditions with OR
SELECT * FROM customers
WHERE city = 'New York' OR city = 'Los Angeles';

-- NOT condition
SELECT * FROM customers
WHERE NOT city = 'New York';

-- IN operator
SELECT * FROM customers
WHERE city IN ('New York', 'Los Angeles', 'Chicago');

-- BETWEEN operator
SELECT * FROM products
WHERE price BETWEEN 10 AND 50;

-- LIKE operator (pattern matching)
SELECT * FROM customers
WHERE email LIKE '%@gmail.com';

-- Wildcard patterns
SELECT * FROM customers
WHERE first_name LIKE 'J%';      -- Starts with J
WHERE last_name LIKE '%son';     -- Ends with son
WHERE email LIKE '%@%.%';        -- Contains @ and .
WHERE phone LIKE '555-____';     -- Exactly 4 characters after 555-

-- IS NULL / IS NOT NULL
SELECT * FROM customers
WHERE phone IS NULL;

SELECT * FROM customers
WHERE phone IS NOT NULL;
```

### Example 3: ORDER BY

```sql
-- Sort ascending (default)
SELECT * FROM customers
ORDER BY last_name;

-- Sort descending
SELECT * FROM customers
ORDER BY registration_date DESC;

-- Multiple column sort
SELECT * FROM customers
ORDER BY city ASC, last_name ASC;

-- Sort by calculated column
SELECT 
    product_name,
    price,
    quantity,
    (price * quantity) AS total_value
FROM products
ORDER BY total_value DESC;

-- Sort with CASE
SELECT * FROM orders
ORDER BY 
    CASE status
        WHEN 'urgent' THEN 1
        WHEN 'high' THEN 2
        WHEN 'normal' THEN 3
        WHEN 'low' THEN 4
    END;
```

### Example 4: LIMIT and OFFSET

```sql
-- MySQL/PostgreSQL: Get first 10 rows
SELECT * FROM customers
LIMIT 10;

-- Get rows 11-20 (pagination)
SELECT * FROM customers
LIMIT 10 OFFSET 10;

-- Alternative syntax
SELECT * FROM customers
LIMIT 10, 10;  -- OFFSET, LIMIT

-- SQL Server: TOP
SELECT TOP 10 * FROM customers;

-- SQL Server: OFFSET FETCH (SQL Server 2012+)
SELECT * FROM customers
ORDER BY customer_id
OFFSET 10 ROWS
FETCH NEXT 10 ROWS ONLY;

-- Oracle: ROWNUM
SELECT * FROM customers
WHERE ROWNUM <= 10;

-- Oracle 12c+: OFFSET FETCH
SELECT * FROM customers
ORDER BY customer_id
OFFSET 10 ROWS FETCH NEXT 10 ROWS ONLY;
```

### Example 5: Aggregate Functions in SELECT

```sql
-- Count rows
SELECT COUNT(*) AS total_customers FROM customers;

-- Count non-null values
SELECT COUNT(phone) AS customers_with_phone FROM customers;

-- Count distinct values
SELECT COUNT(DISTINCT city) AS unique_cities FROM customers;

-- Sum
SELECT SUM(total_amount) AS total_revenue FROM orders;

-- Average
SELECT AVG(price) AS average_price FROM products;

-- Min and Max
SELECT 
    MIN(price) AS lowest_price,
    MAX(price) AS highest_price
FROM products;

-- Multiple aggregates
SELECT 
    COUNT(*) AS total_orders,
    SUM(total_amount) AS total_revenue,
    AVG(total_amount) AS average_order_value,
    MIN(total_amount) AS smallest_order,
    MAX(total_amount) AS largest_order
FROM orders;
```

### Example 6: GROUP BY

```sql
-- Group by single column
SELECT 
    city,
    COUNT(*) AS customer_count
FROM customers
GROUP BY city;

-- Group by multiple columns
SELECT 
    city,
    state,
    COUNT(*) AS customer_count
FROM customers
GROUP BY city, state;

-- Group with aggregate functions
SELECT 
    customer_id,
    COUNT(*) AS order_count,
    SUM(total_amount) AS total_spent,
    AVG(total_amount) AS avg_order_value,
    MIN(order_date) AS first_order,
    MAX(order_date) AS last_order
FROM orders
GROUP BY customer_id;

-- Group by year and month
SELECT 
    YEAR(order_date) AS year,
    MONTH(order_date) AS month,
    COUNT(*) AS order_count,
    SUM(total_amount) AS monthly_revenue
FROM orders
GROUP BY YEAR(order_date), MONTH(order_date)
ORDER BY year DESC, month DESC;
```

### Example 7: HAVING Clause

```sql
-- Filter groups (HAVING is like WHERE for groups)
SELECT 
    customer_id,
    COUNT(*) AS order_count,
    SUM(total_amount) AS total_spent
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 5;

-- Multiple HAVING conditions
SELECT 
    customer_id,
    COUNT(*) AS order_count,
    SUM(total_amount) AS total_spent
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 5 AND SUM(total_amount) > 1000;

-- HAVING with aggregate functions
SELECT 
    product_id,
    AVG(rating) AS avg_rating,
    COUNT(*) AS review_count
FROM product_reviews
GROUP BY product_id
HAVING AVG(rating) >= 4.0 AND COUNT(*) >= 10;
```

### Example 8: CASE Expressions

```sql
-- Simple CASE
SELECT 
    product_name,
    price,
    CASE 
        WHEN price < 10 THEN 'Budget'
        WHEN price BETWEEN 10 AND 50 THEN 'Mid-range'
        WHEN price > 50 THEN 'Premium'
        ELSE 'Unknown'
    END AS price_category
FROM products;

-- CASE in aggregate
SELECT 
    COUNT(*) AS total_orders,
    SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) AS completed_orders,
    SUM(CASE WHEN status = 'pending' THEN 1 ELSE 0 END) AS pending_orders,
    SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END) AS cancelled_orders
FROM orders;

-- CASE with calculations
SELECT 
    product_name,
    price,
    quantity,
    CASE 
        WHEN quantity > 100 THEN price * 0.9
        WHEN quantity > 50 THEN price * 0.95
        ELSE price
    END AS unit_price,
    quantity * CASE 
        WHEN quantity > 100 THEN price * 0.9
        WHEN quantity > 50 THEN price * 0.95
        ELSE price
    END AS total_value
FROM products;
```

### Example 9: String Functions in SELECT

```sql
-- Concatenation
SELECT 
    CONCAT(first_name, ' ', last_name) AS full_name,
    CONCAT(city, ', ', state) AS location
FROM customers;

-- String manipulation
SELECT 
    UPPER(first_name) AS first_name_upper,
    LOWER(last_name) AS last_name_lower,
    LENGTH(email) AS email_length,
    SUBSTRING(phone, 1, 3) AS area_code,
    TRIM(address) AS trimmed_address,
    REPLACE(email, '@', ' AT ') AS masked_email
FROM customers;

-- String functions with conditions
SELECT * FROM customers
WHERE LENGTH(first_name) > 5
  AND UPPER(email) LIKE '%@GMAIL.COM';
```

### Example 10: Date Functions in SELECT

```sql
-- Current date/time
SELECT 
    NOW() AS current_datetime,
    CURDATE() AS current_date,
    CURTIME() AS current_time;

-- Date extraction
SELECT 
    order_date,
    YEAR(order_date) AS year,
    MONTH(order_date) AS month,
    DAY(order_date) AS day,
    DAYNAME(order_date) AS day_name,
    QUARTER(order_date) AS quarter,
    WEEK(order_date) AS week_number
FROM orders;

-- Date calculations
SELECT 
    order_date,
    DATE_ADD(order_date, INTERVAL 7 DAY) AS delivery_date,
    DATEDIFF(CURDATE(), order_date) AS days_since_order,
    TIMESTAMPDIFF(MONTH, order_date, CURDATE()) AS months_since_order
FROM orders;

-- Date formatting
SELECT 
    order_date,
    DATE_FORMAT(order_date, '%Y-%m-%d') AS formatted_date,
    DATE_FORMAT(order_date, '%M %d, %Y') AS readable_date,
    DATE_FORMAT(order_date, '%W, %M %d, %Y at %h:%i %p') AS full_format
FROM orders;
```

---

## UPDATE Operations

### Basic UPDATE Syntax

```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

### Example 1: Update Single Row

```sql
-- Update specific customer
UPDATE customers
SET phone = '555-9999'
WHERE customer_id = 1;

-- Update multiple columns
UPDATE customers
SET 
    phone = '555-8888',
    email = 'newemail@example.com',
    updated_at = NOW()
WHERE customer_id = 1;
```

### Example 2: Update Multiple Rows

```sql
-- Update all customers in a city
UPDATE customers
SET state = 'NY'
WHERE city = 'New York';

-- Update with multiple conditions
UPDATE products
SET 
    price = price * 1.1,
    updated_at = NOW()
WHERE category = 'Electronics' 
  AND price < 100;
```

### Example 3: Update with Calculations

```sql
-- Increase prices by 10%
UPDATE products
SET price = price * 1.10
WHERE category = 'Electronics';

-- Apply discount based on quantity
UPDATE products
SET price = CASE 
    WHEN quantity > 100 THEN price * 0.85
    WHEN quantity > 50 THEN price * 0.90
    ELSE price * 0.95
END
WHERE category = 'Clearance';

-- Update inventory after sale
UPDATE products
SET 
    quantity = quantity - 5,
    last_sold = NOW()
WHERE product_id = 101;
```

### Example 4: Update with Subquery

```sql
-- Update based on another table
UPDATE customers c
SET loyalty_tier = 'Gold'
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
    GROUP BY customer_id
    HAVING SUM(total_amount) > 10000
);

-- Update with correlated subquery
UPDATE products p
SET average_rating = (
    SELECT AVG(rating)
    FROM product_reviews r
    WHERE r.product_id = p.product_id
)
WHERE EXISTS (
    SELECT 1
    FROM product_reviews r
    WHERE r.product_id = p.product_id
);
```

### Example 5: Update with JOIN (MySQL)

```sql
-- Update using JOIN
UPDATE orders o
INNER JOIN customers c ON o.customer_id = c.customer_id
SET o.discount = 0.15
WHERE c.loyalty_tier = 'Gold';

-- Update multiple tables
UPDATE products p
INNER JOIN categories cat ON p.category_id = cat.category_id
SET 
    p.price = p.price * 1.05,
    cat.last_updated = NOW()
WHERE cat.name = 'Electronics';
```

### Example 6: Update with CASE

```sql
-- Conditional updates
UPDATE employees
SET salary = CASE 
    WHEN performance_rating = 'Excellent' THEN salary * 1.15
    WHEN performance_rating = 'Good' THEN salary * 1.10
    WHEN performance_rating = 'Average' THEN salary * 1.05
    ELSE salary
END,
bonus = CASE 
    WHEN performance_rating = 'Excellent' THEN salary * 0.20
    WHEN performance_rating = 'Good' THEN salary * 0.10
    ELSE 0
END
WHERE review_date = CURDATE();
```

### Example 7: Update with LIMIT (MySQL)

```sql
-- Update only first 10 rows
UPDATE products
SET featured = TRUE
WHERE category = 'New Arrivals'
ORDER BY created_at DESC
LIMIT 10;
```

### Example 8: Safe Updates

```sql
-- Always use WHERE clause to avoid updating all rows
-- ❌ DANGEROUS: Updates all rows
UPDATE customers SET city = 'Unknown';

-- ✅ SAFE: Updates specific rows
UPDATE customers 
SET city = 'Unknown'
WHERE city IS NULL;

-- Use transactions for safety
BEGIN TRANSACTION;

UPDATE products
SET price = price * 1.10
WHERE category = 'Electronics';

-- Check the changes
SELECT * FROM products WHERE category = 'Electronics';

-- If correct, commit; otherwise rollback
COMMIT;
-- or
ROLLBACK;
```

---

## DELETE Operations

### Basic DELETE Syntax

```sql
DELETE FROM table_name
WHERE condition;
```

### Example 1: Delete Single Row

```sql
-- Delete specific customer
DELETE FROM customers
WHERE customer_id = 100;

-- Delete with multiple conditions
DELETE FROM orders
WHERE order_id = 500 AND status = 'cancelled';
```

### Example 2: Delete Multiple Rows

```sql
-- Delete all inactive customers
DELETE FROM customers
WHERE is_active = FALSE;

-- Delete old records
DELETE FROM logs
WHERE log_date < DATE_SUB(CURDATE(), INTERVAL 90 DAY);

-- Delete with multiple conditions
DELETE FROM products
WHERE quantity = 0 
  AND last_sold < DATE_SUB(CURDATE(), INTERVAL 1 YEAR);
```

### Example 3: Delete with Subquery

```sql
-- Delete customers with no orders
DELETE FROM customers
WHERE customer_id NOT IN (
    SELECT DISTINCT customer_id
    FROM orders
);

-- Delete using EXISTS
DELETE FROM products
WHERE NOT EXISTS (
    SELECT 1
    FROM order_details
    WHERE order_details.product_id = products.product_id
)
AND created_at < DATE_SUB(CURDATE(), INTERVAL 2 YEAR);
```

### Example 4: Delete with JOIN (MySQL)

```sql
-- Delete using JOIN
DELETE o
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id
WHERE c.is_active = FALSE;

-- Delete from multiple tables
DELETE o, od
FROM orders o
INNER JOIN order_details od ON o.order_id = od.order_id
WHERE o.status = 'cancelled' 
  AND o.order_date < DATE_SUB(CURDATE(), INTERVAL 1 YEAR);
```

### Example 5: Delete with LIMIT (MySQL)

```sql
-- Delete only first 100 rows
DELETE FROM logs
WHERE log_level = 'DEBUG'
ORDER BY log_date ASC
LIMIT 100;
```

### Example 6: Delete All Rows

```sql
-- Delete all rows (slow, logged, can rollback)
DELETE FROM temp_table;

-- Truncate (fast, minimal logging, cannot rollback)
TRUNCATE TABLE temp_table;
```

### Example 7: Safe Deletes

```sql
-- Always use WHERE clause
-- ❌ DANGEROUS: Deletes all rows
DELETE FROM customers;

-- ✅ SAFE: Deletes specific rows
DELETE FROM customers
WHERE is_active = FALSE;

-- Use transactions for safety
BEGIN TRANSACTION;

DELETE FROM orders
WHERE status = 'cancelled' 
  AND order_date < '2020-01-01';

-- Check what would be deleted first
SELECT COUNT(*) FROM orders
WHERE status = 'cancelled' 
  AND order_date < '2020-01-01';

-- If correct, commit; otherwise rollback
COMMIT;
-- or
ROLLBACK;
```

### Example 8: Soft Delete Pattern

```sql
-- Instead of deleting, mark as deleted
UPDATE customers
SET 
    is_deleted = TRUE,
    deleted_at = NOW()
WHERE customer_id = 100;

-- Query only active records
SELECT * FROM customers
WHERE is_deleted = FALSE OR is_deleted IS NULL;

-- Create view for active records
CREATE VIEW active_customers AS
SELECT * FROM customers
WHERE is_deleted = FALSE OR is_deleted IS NULL;
```

---

## MERGE Operations

### MERGE Syntax (SQL Server, Oracle)

```sql
MERGE INTO target_table
USING source_table
ON merge_condition
WHEN MATCHED THEN
    UPDATE SET column1 = value1, column2 = value2
WHEN NOT MATCHED THEN
    INSERT (column1, column2) VALUES (value1, value2)
WHEN NOT MATCHED BY SOURCE THEN
    DELETE;
```

### Example 1: Basic MERGE (SQL Server)

```sql
-- Synchronize customer data
MERGE INTO customers AS target
USING customer_updates AS source
ON target.customer_id = source.customer_id
WHEN MATCHED THEN
    UPDATE SET 
        target.first_name = source.first_name,
        target.last_name = source.last_name,
        target.email = source.email,
        target.updated_at = GETDATE()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (customer_id, first_name, last_name, email, created_at)
    VALUES (source.customer_id, source.first_name, source.last_name, 
            source.email, GETDATE())
WHEN NOT MATCHED BY SOURCE THEN
    DELETE;
```

### Example 2: MERGE with Conditions

```sql
-- Update inventory with conditions
MERGE INTO product_inventory AS target
USING daily_sales AS source
ON target.product_id = source.product_id
WHEN MATCHED AND source.quantity_sold > 0 THEN
    UPDATE SET 
        target.quantity = target.quantity - source.quantity_sold,
        target.last_updated = GETDATE()
WHEN MATCHED AND source.quantity_sold = 0 THEN
    UPDATE SET target.last_checked = GETDATE()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (product_id, quantity, last_updated)
    VALUES (source.product_id, 0, GETDATE());
```

### Example 3: MySQL Alternative to MERGE

```sql
-- INSERT ... ON DUPLICATE KEY UPDATE
INSERT INTO product_inventory (product_id, quantity, last_updated)
VALUES (101, 50, NOW())
ON DUPLICATE KEY UPDATE 
    quantity = quantity + VALUES(quantity),
    last_updated = NOW();

-- Multiple rows
INSERT INTO product_inventory (product_id, quantity, last_updated)
VALUES 
    (101, 50, NOW()),
    (102, 30, NOW()),
    (103, 75, NOW())
ON DUPLICATE KEY UPDATE 
    quantity = quantity + VALUES(quantity),
    last_updated = NOW();
```

### Example 4: PostgreSQL UPSERT

```sql
-- INSERT ... ON CONFLICT
INSERT INTO customers (email, first_name, last_name, phone)
VALUES ('john@example.com', 'John', 'Doe', '555-0100')
ON CONFLICT (email) 
DO UPDATE SET 
    first_name = EXCLUDED.first_name,
    last_name = EXCLUDED.last_name,
    phone = EXCLUDED.phone,
    updated_at = CURRENT_TIMESTAMP;

-- With WHERE clause
INSERT INTO products (sku, name, price, quantity)
VALUES ('SKU001', 'Product A', 29.99, 100)
ON CONFLICT (sku)
DO UPDATE SET 
    price = EXCLUDED.price,
    quantity = products.quantity + EXCLUDED.quantity,
    updated_at = CURRENT_TIMESTAMP
WHERE products.price != EXCLUDED.price;
```

---

## Best Practices

### 1. Always Use WHERE Clause

```sql
-- ❌ BAD: Updates/Deletes all rows
UPDATE customers SET city = 'Unknown';
DELETE FROM orders;

-- ✅ GOOD: Specific conditions
UPDATE customers SET city = 'Unknown' WHERE city IS NULL;
DELETE FROM orders WHERE status = 'cancelled';
```

### 2. Use Transactions for Safety

```sql
-- ✅ GOOD: Wrap in transaction
BEGIN TRANSACTION;

UPDATE products SET price = price * 1.10 WHERE category = 'Electronics';

-- Verify changes
SELECT * FROM products WHERE category = 'Electronics';

-- Commit if correct, rollback if not
COMMIT;
-- or ROLLBACK;
```

### 3. Test with SELECT First

```sql
-- ✅ GOOD: Test query first
-- Step 1: SELECT to see what will be affected
SELECT * FROM customers WHERE registration_date < '2020-01-01';

-- Step 2: If correct, change to DELETE
DELETE FROM customers WHERE registration_date < '2020-01-01';
```

### 4. Use LIMIT for Large Operations

```sql
-- ✅ GOOD: Process in batches
DELETE FROM logs
WHERE log_date < DATE_SUB(CURDATE(), INTERVAL 90 DAY)
LIMIT 1000;

-- Repeat until no more rows affected
```

### 5. Backup Before Bulk Operations

```sql
-- ✅ GOOD: Create backup
CREATE TABLE customers_backup AS
SELECT * FROM customers;

-- Perform operation
UPDATE customers SET loyalty_tier = 'Silver' WHERE total_spent > 1000;

-- If something goes wrong, restore
TRUNCATE TABLE customers;
INSERT INTO customers SELECT * FROM customers_backup;
```

### 6. Use Appropriate Indexes

```sql
-- ✅ GOOD: Index columns used in WHERE
CREATE INDEX idx_customer_email ON customers(email);
CREATE INDEX idx_order_date ON orders(order_date);
CREATE INDEX idx_product_category ON products(category_id);

-- Queries will be faster
SELECT * FROM customers WHERE email = 'john@example.com';
DELETE FROM orders WHERE order_date < '2020-01-01';
```

### 7. Avoid SELECT *

```sql
-- ❌ BAD: Retrieves all columns
SELECT * FROM customers;

-- ✅ GOOD: Specify needed columns
SELECT customer_id, first_name, last_name, email FROM customers;
```

### 8. Use Parameterized Queries

```sql
-- ✅ GOOD: Prevents SQL injection
-- Application code (pseudo-code)
query = "SELECT * FROM customers WHERE email = ?"
execute(query, [user_input])

-- ❌ BAD: SQL injection vulnerability
query = "SELECT * FROM customers WHERE email = '" + user_input + "'"
```

### 9. Monitor Query Performance

```sql
-- MySQL: Explain query
EXPLAIN SELECT * FROM orders WHERE customer_id = 100;

-- SQL Server: Show execution plan
SET SHOWPLAN_TEXT ON;
GO
SELECT * FROM orders WHERE customer_id = 100;
GO

-- PostgreSQL: Analyze query
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_id = 100;
```

### 10. Use Appropriate Data Types

```sql
-- ✅ GOOD: Efficient data types
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    status ENUM('pending','completed','cancelled') NOT NULL
);

-- ❌ BAD: Inefficient data types
CREATE TABLE orders (
    order_id VARCHAR(50) PRIMARY KEY,
    customer_id VARCHAR(50) NOT NULL,
    order_date VARCHAR(50) NOT NULL,
    total_amount VARCHAR(50) NOT NULL,
    status VARCHAR(50) NOT NULL
);
```

---

## Summary

This section covered:
- ✅ INSERT operations (single, multiple, bulk, upsert)
- ✅ SELECT queries (filtering, sorting, grouping, aggregation)
- ✅ UPDATE operations (simple, complex, with joins)
- ✅ DELETE operations (safe deletion practices)
- ✅ MERGE operations (synchronization)
- ✅ Best practices for DML operations

**Next:** [Constraints](../03-constraints/README.md)

---

[← Back to Basics](../01-basics/README.md) | [Main](../README.md) | [Next: Constraints →](../03-constraints/README.md)