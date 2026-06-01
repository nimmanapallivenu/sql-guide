# SQL Views

## Table of Contents
1. [Introduction to Views](#introduction-to-views)
2. [Creating Views](#creating-views)
3. [Querying Views](#querying-views)
4. [Updatable Views](#updatable-views)
5. [Materialized Views](#materialized-views)
6. [Indexed Views](#indexed-views)
7. [View Management](#view-management)
8. [Security with Views](#security-with-views)
9. [Performance Considerations](#performance-considerations)
10. [Best Practices](#best-practices)

---

## Introduction to Views

A **View** is a virtual table based on the result set of a SQL query. It contains rows and columns just like a real table, but doesn't store data physically (except for materialized views).

### Key Characteristics

- **Virtual Table**: No physical storage (regular views)
- **Simplification**: Hide complex queries behind simple names
- **Security**: Restrict access to specific columns/rows
- **Abstraction**: Provide consistent interface despite schema changes
- **Reusability**: Define once, use many times

### View Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    VIEW ARCHITECTURE                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐                                           │
│  │   User Query │                                           │
│  │  SELECT *    │                                           │
│  │  FROM view   │                                           │
│  └──────┬───────┘                                           │
│         │                                                    │
│         ▼                                                    │
│  ┌──────────────┐                                           │
│  │  View        │  ← Virtual table (no data storage)       │
│  │  Definition  │                                           │
│  └──────┬───────┘                                           │
│         │                                                    │
│         ▼                                                    │
│  ┌──────────────┐                                           │
│  │  Base Tables │  ← Actual data storage                   │
│  │  (Physical)  │                                           │
│  └──────────────┘                                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Types of Views

```
┌──────────────────────────────────────────────────────────┐
│                    TYPES OF VIEWS                         │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  1. Simple Views                                          │
│     - Based on single table                              │
│     - No aggregate functions                             │
│     - Usually updatable                                  │
│                                                           │
│  2. Complex Views                                         │
│     - Multiple tables (joins)                            │
│     - Aggregate functions                                │
│     - GROUP BY clauses                                   │
│     - Usually read-only                                  │
│                                                           │
│  3. Materialized Views                                    │
│     - Physical storage of results                        │
│     - Periodic refresh                                   │
│     - Better performance                                 │
│                                                           │
│  4. Indexed Views                                         │
│     - Materialized with indexes                          │
│     - SQL Server specific                                │
│     - Significant performance boost                      │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Sample Tables

```sql
-- Create sample tables
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(20),
    city VARCHAR(50),
    state VARCHAR(50),
    country VARCHAR(50),
    registration_date DATE,
    is_active BOOLEAN DEFAULT TRUE
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL,
    status VARCHAR(20),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_name VARCHAR(100),
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);

-- Insert sample data
INSERT INTO customers VALUES
(1, 'John', 'Doe', 'john@email.com', '555-0101', 'New York', 'NY', 'USA', '2023-01-15', TRUE),
(2, 'Jane', 'Smith', 'jane@email.com', '555-0102', 'Los Angeles', 'CA', 'USA', '2023-02-20', TRUE),
(3, 'Bob', 'Johnson', 'bob@email.com', '555-0103', 'Chicago', 'IL', 'USA', '2023-03-10', FALSE);

INSERT INTO orders VALUES
(1, 1, '2023-06-01', 150.00, 'Completed'),
(2, 1, '2023-06-15', 200.00, 'Completed'),
(3, 2, '2023-06-10', 175.00, 'Pending'),
(4, 3, '2023-06-20', 300.00, 'Cancelled');

INSERT INTO order_items VALUES
(1, 1, 'Product A', 2, 50.00),
(2, 1, 'Product B', 1, 50.00),
(3, 2, 'Product C', 4, 50.00),
(4, 3, 'Product A', 3, 50.00),
(5, 3, 'Product D', 1, 25.00);
```

---

## Creating Views

### Basic Syntax

```sql
CREATE VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

### Example 1: Simple View

```sql
-- Create a view of active customers
CREATE VIEW active_customers AS
SELECT 
    customer_id,
    first_name,
    last_name,
    email,
    city,
    state
FROM customers
WHERE is_active = TRUE;

-- Query the view
SELECT * FROM active_customers;
```

**Result:**
```
customer_id | first_name | last_name | email           | city        | state
------------|------------|-----------|-----------------|-------------|------
1           | John       | Doe       | john@email.com  | New York    | NY
2           | Jane       | Smith     | jane@email.com  | Los Angeles | CA
```

### Example 2: View with Calculated Columns

```sql
-- Create view with full name
CREATE VIEW customer_summary AS
SELECT 
    customer_id,
    CONCAT(first_name, ' ', last_name) AS full_name,
    email,
    CONCAT(city, ', ', state) AS location,
    YEAR(CURDATE()) - YEAR(registration_date) AS years_as_customer
FROM customers;

-- Query the view
SELECT * FROM customer_summary;
```

### Example 3: View with Joins

```sql
-- Create view joining customers and orders
CREATE VIEW customer_orders AS
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    o.order_id,
    o.order_date,
    o.total_amount,
    o.status
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;

-- Query the view
SELECT * FROM customer_orders
WHERE status = 'Completed';
```

### Example 4: View with Aggregates

```sql
-- Create view with customer statistics
CREATE VIEW customer_stats AS
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    COUNT(o.order_id) AS total_orders,
    COALESCE(SUM(o.total_amount), 0) AS total_spent,
    COALESCE(AVG(o.total_amount), 0) AS avg_order_value,
    MAX(o.order_date) AS last_order_date
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name;

-- Query the view
SELECT * FROM customer_stats
ORDER BY total_spent DESC;
```

### Example 5: View with Subquery

```sql
-- Create view showing customers with above-average spending
CREATE VIEW high_value_customers AS
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    c.email,
    SUM(o.total_amount) AS total_spent
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name, c.email
HAVING SUM(o.total_amount) > (
    SELECT AVG(total_spent)
    FROM (
        SELECT SUM(total_amount) AS total_spent
        FROM orders
        GROUP BY customer_id
    ) AS avg_calc
);
```

### Example 6: View with UNION

```sql
-- Create view combining different customer segments
CREATE VIEW all_customer_segments AS
SELECT 
    customer_id,
    first_name,
    last_name,
    'VIP' AS segment
FROM customers
WHERE customer_id IN (
    SELECT customer_id 
    FROM orders 
    GROUP BY customer_id 
    HAVING SUM(total_amount) > 500
)
UNION
SELECT 
    customer_id,
    first_name,
    last_name,
    'Regular' AS segment
FROM customers
WHERE customer_id IN (
    SELECT customer_id 
    FROM orders 
    GROUP BY customer_id 
    HAVING SUM(total_amount) BETWEEN 100 AND 500
)
UNION
SELECT 
    customer_id,
    first_name,
    last_name,
    'New' AS segment
FROM customers
WHERE customer_id NOT IN (SELECT DISTINCT customer_id FROM orders);
```

### Example 7: CREATE OR REPLACE VIEW

```sql
-- MySQL
CREATE OR REPLACE VIEW active_customers AS
SELECT 
    customer_id,
    first_name,
    last_name,
    email,
    phone,  -- Added phone column
    city,
    state
FROM customers
WHERE is_active = TRUE;

-- SQL Server
ALTER VIEW active_customers AS
SELECT 
    customer_id,
    first_name,
    last_name,
    email,
    phone,
    city,
    state
FROM customers
WHERE is_active = TRUE;
```

### Example 8: View with CHECK OPTION

```sql
-- Create view with CHECK OPTION
CREATE VIEW ny_customers AS
SELECT 
    customer_id,
    first_name,
    last_name,
    email,
    state
FROM customers
WHERE state = 'NY'
WITH CHECK OPTION;

-- This will work
INSERT INTO ny_customers VALUES (10, 'Alice', 'Brown', 'alice@email.com', 'NY');

-- This will fail (state is not NY)
INSERT INTO ny_customers VALUES (11, 'Charlie', 'Wilson', 'charlie@email.com', 'CA');
```

---

## Querying Views

Views can be queried just like regular tables.

### Example 1: Basic SELECT

```sql
-- Query view like a table
SELECT * FROM active_customers;

-- With WHERE clause
SELECT * FROM active_customers
WHERE state = 'NY';

-- With ORDER BY
SELECT * FROM customer_stats
ORDER BY total_spent DESC
LIMIT 5;
```

### Example 2: Joining Views

```sql
-- Join views with tables
SELECT 
    ac.first_name,
    ac.last_name,
    cs.total_orders,
    cs.total_spent
FROM active_customers ac
INNER JOIN customer_stats cs ON ac.customer_id = cs.customer_id
WHERE cs.total_orders > 2;
```

### Example 3: Aggregating View Results

```sql
-- Aggregate data from view
SELECT 
    state,
    COUNT(*) AS customer_count,
    AVG(total_spent) AS avg_spent_per_customer
FROM customer_stats cs
INNER JOIN customers c ON cs.customer_id = c.customer_id
GROUP BY state;
```

### Example 4: Nested Views

```sql
-- Create view based on another view
CREATE VIEW top_customers AS
SELECT *
FROM customer_stats
WHERE total_orders >= 2
ORDER BY total_spent DESC;

-- Query the nested view
SELECT * FROM top_customers;
```

---

## Updatable Views

Some views allow INSERT, UPDATE, and DELETE operations.

### Updatable View Requirements

A view is updatable if it meets these conditions:
- Based on a single table
- No DISTINCT clause
- No GROUP BY or HAVING
- No aggregate functions
- No UNION or UNION ALL
- No subqueries in SELECT list
- All NOT NULL columns included (for INSERT)

### Example 1: Simple Updatable View

```sql
-- Create updatable view
CREATE VIEW customer_contact AS
SELECT 
    customer_id,
    first_name,
    last_name,
    email,
    phone
FROM customers;

-- UPDATE through view
UPDATE customer_contact
SET phone = '555-9999'
WHERE customer_id = 1;

-- INSERT through view
INSERT INTO customer_contact (first_name, last_name, email, phone)
VALUES ('David', 'Lee', 'david@email.com', '555-0104');

-- DELETE through view
DELETE FROM customer_contact
WHERE customer_id = 3;
```

### Example 2: View with WITH CHECK OPTION

```sql
-- Create view with constraint
CREATE VIEW active_customer_contact AS
SELECT 
    customer_id,
    first_name,
    last_name,
    email,
    is_active
FROM customers
WHERE is_active = TRUE
WITH CHECK OPTION;

-- This UPDATE will work
UPDATE active_customer_contact
SET email = 'newemail@email.com'
WHERE customer_id = 1;

-- This UPDATE will fail (violates CHECK OPTION)
UPDATE active_customer_contact
SET is_active = FALSE
WHERE customer_id = 1;
```

### Example 3: Non-Updatable View

```sql
-- This view is NOT updatable (has aggregate functions)
CREATE VIEW order_summary AS
SELECT 
    customer_id,
    COUNT(*) AS order_count,
    SUM(total_amount) AS total_spent
FROM orders
GROUP BY customer_id;

-- This will fail
UPDATE order_summary
SET order_count = 5
WHERE customer_id = 1;  -- ERROR: Cannot update aggregate view
```

### Example 4: INSTEAD OF Triggers (SQL Server)

```sql
-- SQL Server: Make non-updatable view updatable with trigger
CREATE VIEW customer_order_summary AS
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name;

-- Create INSTEAD OF trigger
CREATE TRIGGER trg_update_customer_order_summary
ON customer_order_summary
INSTEAD OF UPDATE
AS
BEGIN
    UPDATE customers
    SET first_name = i.first_name,
        last_name = i.last_name
    FROM customers c
    INNER JOIN inserted i ON c.customer_id = i.customer_id;
END;
```

---

## Materialized Views

Materialized views store the query results physically, improving query performance.

### PostgreSQL Materialized Views

```sql
-- Create materialized view
CREATE MATERIALIZED VIEW mv_customer_stats AS
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    COUNT(o.order_id) AS total_orders,
    COALESCE(SUM(o.total_amount), 0) AS total_spent,
    MAX(o.order_date) AS last_order_date
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name;

-- Query materialized view (fast, uses stored data)
SELECT * FROM mv_customer_stats;

-- Refresh materialized view
REFRESH MATERIALIZED VIEW mv_customer_stats;

-- Refresh without locking (PostgreSQL 9.4+)
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_customer_stats;

-- Drop materialized view
DROP MATERIALIZED VIEW mv_customer_stats;
```

### Oracle Materialized Views

```sql
-- Create materialized view with automatic refresh
CREATE MATERIALIZED VIEW mv_customer_stats
BUILD IMMEDIATE
REFRESH FAST ON COMMIT
AS
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    COUNT(o.order_id) AS total_orders,
    SUM(o.total_amount) AS total_spent
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name;

-- Manual refresh
EXEC DBMS_MVIEW.REFRESH('mv_customer_stats');

-- Refresh options:
-- COMPLETE: Full refresh
-- FAST: Incremental refresh using logs
-- FORCE: Fast if possible, otherwise complete
```

### MySQL Alternative (Summary Tables)

```sql
-- MySQL doesn't have native materialized views
-- Create summary table instead
CREATE TABLE customer_stats_cache (
    customer_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    total_orders INT,
    total_spent DECIMAL(10,2),
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Populate/refresh the cache
INSERT INTO customer_stats_cache
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    COUNT(o.order_id),
    COALESCE(SUM(o.total_amount), 0),
    NOW()
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
ON DUPLICATE KEY UPDATE
    total_orders = VALUES(total_orders),
    total_spent = VALUES(total_spent),
    last_updated = NOW();

-- Create event to auto-refresh (MySQL)
CREATE EVENT refresh_customer_stats
ON SCHEDULE EVERY 1 HOUR
DO
    INSERT INTO customer_stats_cache
    SELECT 
        c.customer_id,
        c.first_name,
        c.last_name,
        COUNT(o.order_id),
        COALESCE(SUM(o.total_amount), 0),
        NOW()
    FROM customers c
    LEFT JOIN orders o ON c.customer_id = o.customer_id
    GROUP BY c.customer_id, c.first_name, c.last_name
    ON DUPLICATE KEY UPDATE
        total_orders = VALUES(total_orders),
        total_spent = VALUES(total_spent),
        last_updated = NOW();
```

---

## Indexed Views

SQL Server supports indexed views (also called materialized views in SQL Server).

### Example 1: Create Indexed View

```sql
-- SQL Server: Create indexed view
CREATE VIEW dbo.vw_customer_totals
WITH SCHEMABINDING
AS
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    COUNT_BIG(*) AS order_count,
    SUM(o.total_amount) AS total_spent
FROM dbo.customers c
INNER JOIN dbo.orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name;

-- Create unique clustered index (makes it indexed view)
CREATE UNIQUE CLUSTERED INDEX idx_customer_totals
ON dbo.vw_customer_totals(customer_id);

-- Create additional non-clustered indexes
CREATE NONCLUSTERED INDEX idx_total_spent
ON dbo.vw_customer_totals(total_spent);
```

### Example 2: Requirements for Indexed Views

```sql
-- Must use SCHEMABINDING
-- Must use two-part names (schema.table)
-- Must use COUNT_BIG instead of COUNT
-- Cannot use:
--   - OUTER JOIN
--   - UNION
--   - DISTINCT
--   - TOP
--   - Subqueries
--   - Derived tables
--   - Common table expressions
```

---

## View Management

### Viewing View Definitions

```sql
-- MySQL
SHOW CREATE VIEW active_customers;

-- SQL Server
SELECT definition
FROM sys.sql_modules
WHERE object_id = OBJECT_ID('active_customers');

-- PostgreSQL
SELECT definition
FROM pg_views
WHERE viewname = 'active_customers';

-- Oracle
SELECT text
FROM user_views
WHERE view_name = 'ACTIVE_CUSTOMERS';
```

### Listing All Views

```sql
-- MySQL
SHOW FULL TABLES WHERE table_type = 'VIEW';

-- SQL Server
SELECT name, create_date, modify_date
FROM sys.views;

-- PostgreSQL
SELECT schemaname, viewname
FROM pg_views
WHERE schemaname NOT IN ('pg_catalog', 'information_schema');

-- Oracle
SELECT view_name
FROM user_views;
```

### Altering Views

```sql
-- MySQL
CREATE OR REPLACE VIEW active_customers AS
SELECT 
    customer_id,
    first_name,
    last_name,
    email,
    phone,
    city
FROM customers
WHERE is_active = TRUE;

-- SQL Server
ALTER VIEW active_customers AS
SELECT 
    customer_id,
    first_name,
    last_name,
    email,
    phone,
    city
FROM customers
WHERE is_active = TRUE;

-- PostgreSQL
CREATE OR REPLACE VIEW active_customers AS
SELECT 
    customer_id,
    first_name,
    last_name,
    email,
    phone,
    city
FROM customers
WHERE is_active = TRUE;
```

### Dropping Views

```sql
-- Drop single view
DROP VIEW active_customers;

-- Drop if exists
DROP VIEW IF EXISTS active_customers;

-- Drop multiple views
DROP VIEW active_customers, customer_stats, high_value_customers;

-- SQL Server: Drop with dependencies
DROP VIEW active_customers CASCADE;
```

### View Dependencies

```sql
-- SQL Server: Find view dependencies
SELECT 
    OBJECT_NAME(referencing_id) AS view_name,
    OBJECT_NAME(referenced_id) AS referenced_object
FROM sys.sql_expression_dependencies
WHERE referencing_id = OBJECT_ID('customer_stats');

-- PostgreSQL: Find view dependencies
SELECT 
    dependent_view.relname AS view_name,
    source_table.relname AS referenced_table
FROM pg_depend
JOIN pg_rewrite ON pg_depend.objid = pg_rewrite.oid
JOIN pg_class AS dependent_view ON pg_rewrite.ev_class = dependent_view.oid
JOIN pg_class AS source_table ON pg_depend.refobjid = source_table.oid
WHERE dependent_view.relname = 'customer_stats';
```

---

## Security with Views

Views provide an excellent way to implement security and data access control.

### Example 1: Column-Level Security

```sql
-- Hide sensitive columns
CREATE VIEW public_customer_info AS
SELECT 
    customer_id,
    first_name,
    last_name,
    city,
    state
    -- Excludes: email, phone, registration_date
FROM customers;

-- Grant access to view only
GRANT SELECT ON public_customer_info TO public_user;
REVOKE SELECT ON customers FROM public_user;
```

### Example 2: Row-Level Security

```sql
-- Show only active customers
CREATE VIEW active_customers_only AS
SELECT *
FROM customers
WHERE is_active = TRUE;

-- Show only customers from specific region
CREATE VIEW regional_customers AS
SELECT *
FROM customers
WHERE state IN ('NY', 'NJ', 'CT');

-- Grant access
GRANT SELECT ON regional_customers TO regional_manager;
```

### Example 3: User-Specific Views

```sql
-- SQL Server: View showing only current user's data
CREATE VIEW my_orders AS
SELECT 
    o.order_id,
    o.order_date,
    o.total_amount,
    o.status
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id
WHERE c.email = SYSTEM_USER;

-- PostgreSQL: Similar approach
CREATE VIEW my_orders AS
SELECT 
    o.order_id,
    o.order_date,
    o.total_amount,
    o.status
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id
WHERE c.email = current_user;
```

### Example 4: Masked Data View

```sql
-- Create view with masked sensitive data
CREATE VIEW customer_masked AS
SELECT 
    customer_id,
    first_name,
    last_name,
    CONCAT(LEFT(email, 3), '***@', SUBSTRING_INDEX(email, '@', -1)) AS email_masked,
    CONCAT('***-', RIGHT(phone, 4)) AS phone_masked,
    city,
    state
FROM customers;
```

---

## Performance Considerations

### Example 1: View Performance Analysis

```sql
-- Check view execution plan
EXPLAIN SELECT * FROM customer_stats WHERE total_orders > 5;

-- Compare with direct query
EXPLAIN 
SELECT 
    c.customer_id,
    COUNT(o.order_id) AS total_orders
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id
HAVING COUNT(o.order_id) > 5;
```

### Example 2: Indexed Base Tables

```sql
-- Create indexes on base tables used in views
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_orders_date ON orders(order_date);
CREATE INDEX idx_customers_state ON customers(state);
```

### Example 3: Avoid Complex Nested Views

```sql
-- ❌ Bad: Multiple levels of nested views
CREATE VIEW view_level_1 AS SELECT * FROM customers;
CREATE VIEW view_level_2 AS SELECT * FROM view_level_1 WHERE is_active = TRUE;
CREATE VIEW view_level_3 AS SELECT * FROM view_level_2 WHERE state = 'NY';

-- ✅ Good: Single view with all logic
CREATE VIEW ny_active_customers AS
SELECT *
FROM customers
WHERE is_active = TRUE AND state = 'NY';
```

---

## Best Practices

### 1. Use Descriptive Names

```sql
-- ✅ Good: Clear, descriptive names
CREATE VIEW active_customers_with_orders AS
SELECT DISTINCT c.*
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
WHERE c.is_active = TRUE;

-- ❌ Bad: Unclear abbreviations
CREATE VIEW ac_wo AS
SELECT DISTINCT c.*
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
WHERE c.is_active = TRUE;
```

### 2. Document View Purpose

```sql
-- ✅ Good: Well-documented view
/*
 * View: customer_lifetime_value
 * Purpose: Calculate customer lifetime value for marketing analysis
 * Dependencies: customers, orders tables
 * Refresh: Real-time (regular view)
 * Owner: Marketing Team
 * Created: 2023-01-15
 */
CREATE VIEW customer_lifetime_value AS
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    COUNT(o.order_id) AS total_orders,
    SUM(o.total_amount) AS lifetime_value,
    AVG(o.total_amount) AS avg_order_value
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name;
```

### 3. Keep Views Simple

```sql
-- ✅ Good: Simple, focused view
CREATE VIEW recent_orders AS
SELECT 
    order_id,
    customer_id,
    order_date,
    total_amount
FROM orders
WHERE order_date >= DATE_SUB(CURDATE(), INTERVAL 30 DAY);

-- ❌ Bad: Overly complex view
CREATE VIEW complex_analysis AS
SELECT 
    c.customer_id,
    -- 50+ columns with complex calculations
    -- Multiple subqueries
    -- Multiple joins
    -- Complex CASE statements
FROM customers c
-- Multiple complex joins...
```

### 4. Use Views for Security

```sql
-- ✅ Good: Restrict sensitive data
CREATE VIEW employee_public_info AS
SELECT 
    employee_id,
    first_name,
    last_name,
    department,
    hire_date
    -- Excludes: salary, SSN, performance reviews
FROM employees;

GRANT SELECT ON employee_public_info TO hr_viewer;
```

### 5. Consider Materialized Views for Heavy Queries

```sql
-- ✅ Good: Use materialized view for expensive aggregations
CREATE MATERIALIZED VIEW daily_sales_summary AS
SELECT 
    DATE(order_date) AS sale_date,
    COUNT(*) AS order_count,
    SUM(total_amount) AS total_sales,
    AVG(total_amount) AS avg_order_value
FROM orders
GROUP BY DATE(order_date);

-- Refresh nightly
-- Schedule: 2 AM daily
```

### 6. Use WITH CHECK OPTION for Updatable Views

```sql
-- ✅ Good: Prevent invalid updates
CREATE VIEW premium_customers AS
SELECT *
FROM customers
WHERE total_purchases > 1000
WITH CHECK OPTION;
```

### 7. Avoid SELECT * in Views

```sql
-- ✅ Good: Explicit columns
CREATE VIEW customer_summary AS
SELECT 
    customer_id,
    first_name,
    last_name,
    email,
    registration_date
FROM customers;

-- ❌ Bad: SELECT *
CREATE VIEW customer_summary AS
SELECT *
FROM customers;
```

### 8. Test View Performance

```sql
-- ✅ Good: Test and optimize
EXPLAIN ANALYZE
SELECT * FROM customer_stats WHERE total_orders > 10;

-- Add indexes if needed
CREATE INDEX idx_customer_orders ON orders(customer_id);
```

---

## Summary

This section covered:
- ✅ Creating and managing views
- ✅ Simple and complex views
- ✅ Updatable views with CHECK OPTION
- ✅ Materialized views for performance
- ✅ Indexed views (SQL Server)
- ✅ View security and access control
- ✅ Performance considerations
- ✅ Best practices for view design

**Next:** [Indexes](../09-indexes/README.md)

---

[← Back to Main](../README.md) | [Next: Indexes →](../09-indexes/README.md)