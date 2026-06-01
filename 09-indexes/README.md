# SQL Indexes

## Table of Contents
1. [Introduction to Indexes](#introduction-to-indexes)
2. [Clustered Indexes](#clustered-indexes)
3. [Non-Clustered Indexes](#non-clustered-indexes)
4. [Unique Indexes](#unique-indexes)
5. [Composite Indexes](#composite-indexes)
6. [Covering Indexes](#covering-indexes)
7. [Full-Text Indexes](#full-text-indexes)
8. [Partial Indexes](#partial-indexes)
9. [Index Maintenance](#index-maintenance)
10. [Performance Considerations](#performance-considerations)
11. [Best Practices](#best-practices)

---

## Introduction to Indexes

An **Index** is a database object that improves the speed of data retrieval operations on a table at the cost of additional storage space and slower write operations.

### How Indexes Work

```
┌─────────────────────────────────────────────────────────────┐
│                    INDEX STRUCTURE                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  WITHOUT INDEX (Table Scan):                                │
│  ┌────┬────────┬─────────┬────────┐                        │
│  │ ID │  Name  │  Email  │  City  │  ← Scan all rows       │
│  ├────┼────────┼─────────┼────────┤                        │
│  │ 1  │ John   │ j@e.com │ NY     │                        │
│  │ 2  │ Jane   │ ja@e.com│ LA     │                        │
│  │ 3  │ Bob    │ b@e.com │ NY     │                        │
│  │ ... (1 million rows)            │                        │
│  └────┴────────┴─────────┴────────┘                        │
│                                                              │
│  WITH INDEX (B-Tree):                                       │
│           ┌─────────┐                                       │
│           │   NY    │  ← Root                               │
│           └────┬────┘                                       │
│         ┌──────┴──────┐                                     │
│    ┌────┴───┐    ┌───┴────┐                                │
│    │  LA    │    │  SF    │  ← Branches                    │
│    └────┬───┘    └───┬────┘                                │
│    ┌────┴───┐   ┌────┴───┐                                 │
│    │ Row 2  │   │ Row 1  │  ← Leaf nodes (pointers)        │
│    │ Row 5  │   │ Row 3  │                                 │
│    └────────┘   └────────┘                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Index Types Overview

```
┌──────────────────────────────────────────────────────────┐
│                    INDEX TYPES                            │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  1. Clustered Index                                       │
│     - Physical order of data                             │
│     - One per table                                      │
│     - Usually on primary key                             │
│                                                           │
│  2. Non-Clustered Index                                   │
│     - Separate structure from data                       │
│     - Multiple per table                                 │
│     - Contains pointers to data                          │
│                                                           │
│  3. Unique Index                                          │
│     - Ensures uniqueness                                 │
│     - Can be clustered or non-clustered                  │
│                                                           │
│  4. Composite Index                                       │
│     - Multiple columns                                   │
│     - Column order matters                               │
│                                                           │
│  5. Covering Index                                        │
│     - Includes all query columns                         │
│     - No table lookup needed                             │
│                                                           │
│  6. Full-Text Index                                       │
│     - Text search optimization                           │
│     - Special syntax                                     │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Sample Tables

```sql
-- Create sample tables
CREATE TABLE employees (
    employee_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(20),
    department VARCHAR(50),
    salary DECIMAL(10,2),
    hire_date DATE,
    city VARCHAR(50),
    state VARCHAR(2),
    zip_code VARCHAR(10)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    ship_date DATE,
    total_amount DECIMAL(10,2),
    status VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100) NOT NULL,
    description TEXT,
    category VARCHAR(50),
    price DECIMAL(10,2),
    stock_quantity INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert sample data
INSERT INTO employees (first_name, last_name, email, department, salary, hire_date, city, state)
VALUES 
('John', 'Doe', 'john@company.com', 'Sales', 60000, '2020-01-15', 'New York', 'NY'),
('Jane', 'Smith', 'jane@company.com', 'IT', 75000, '2019-06-20', 'San Francisco', 'CA'),
('Bob', 'Johnson', 'bob@company.com', 'Sales', 55000, '2021-03-10', 'Chicago', 'IL');
```

---

## Clustered Indexes

A **Clustered Index** determines the physical order of data in a table. A table can have only one clustered index.

### Characteristics

- **Physical Order**: Data rows are stored in index order
- **One Per Table**: Only one clustered index allowed
- **Primary Key**: Usually created on primary key automatically
- **Fast Range Queries**: Efficient for range scans
- **Slower Inserts**: May require data reorganization

### Example 1: Create Clustered Index (SQL Server)

```sql
-- SQL Server: Explicit clustered index
CREATE CLUSTERED INDEX idx_employee_id
ON employees(employee_id);

-- Primary key creates clustered index by default
CREATE TABLE employees (
    employee_id INT PRIMARY KEY CLUSTERED,  -- Clustered
    first_name VARCHAR(50),
    last_name VARCHAR(50)
);
```

### Example 2: Clustered Index on Non-Primary Key

```sql
-- SQL Server: Clustered index on different column
CREATE TABLE sales_data (
    sale_id INT PRIMARY KEY NONCLUSTERED,  -- Non-clustered PK
    sale_date DATE NOT NULL,
    amount DECIMAL(10,2)
);

-- Create clustered index on date for time-series queries
CREATE CLUSTERED INDEX idx_sale_date
ON sales_data(sale_date);
```

### Example 3: MySQL InnoDB Clustered Index

```sql
-- MySQL InnoDB: Primary key is always clustered
CREATE TABLE orders (
    order_id INT PRIMARY KEY,  -- Automatically clustered
    customer_id INT,
    order_date DATE
);

-- If no primary key, InnoDB uses:
-- 1. First UNIQUE NOT NULL index
-- 2. Hidden 6-byte row ID (internal)
```

### Visual Representation

```
┌─────────────────────────────────────────────────────────┐
│              CLUSTERED INDEX STRUCTURE                   │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  Index Pages (B-Tree):                                  │
│         ┌──────────┐                                    │
│         │  Root    │                                    │
│         └────┬─────┘                                    │
│         ┌────┴────┐                                     │
│    ┌────┴───┐ ┌──┴────┐                                │
│    │Branch 1│ │Branch2│                                │
│    └────┬───┘ └──┬────┘                                │
│         │        │                                      │
│  Data Pages (Leaf Level):                              │
│    ┌────┴────────┴────┐                                │
│    │ Actual Data Rows │  ← Data stored in index order │
│    │ ID=1, Name=Alice │                                │
│    │ ID=2, Name=Bob   │                                │
│    │ ID=3, Name=Carol │                                │
│    └──────────────────┘                                │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## Non-Clustered Indexes

A **Non-Clustered Index** creates a separate structure that contains indexed columns and pointers to data rows.

### Characteristics

- **Separate Structure**: Index stored separately from data
- **Multiple Allowed**: Can have many per table
- **Pointer to Data**: Contains row locator
- **Additional Storage**: Requires extra disk space
- **Faster Lookups**: Optimizes specific queries

### Example 1: Create Non-Clustered Index

```sql
-- Basic non-clustered index
CREATE INDEX idx_employee_lastname
ON employees(last_name);

-- Multiple columns
CREATE INDEX idx_employee_name
ON employees(last_name, first_name);

-- With included columns (SQL Server)
CREATE INDEX idx_employee_dept
ON employees(department)
INCLUDE (salary, hire_date);
```

### Example 2: Index on Foreign Key

```sql
-- Index foreign key for join performance
CREATE INDEX idx_orders_customer
ON orders(customer_id);

-- Composite index for filtered queries
CREATE INDEX idx_orders_customer_date
ON orders(customer_id, order_date);
```

### Example 3: Index for WHERE Clauses

```sql
-- Index for common WHERE conditions
CREATE INDEX idx_orders_status
ON orders(status);

CREATE INDEX idx_orders_date_range
ON orders(order_date);

-- Composite for multiple conditions
CREATE INDEX idx_orders_status_date
ON orders(status, order_date);
```

### Example 4: Descending Index

```sql
-- MySQL 8.0+: Descending index
CREATE INDEX idx_orders_date_desc
ON orders(order_date DESC);

-- Composite with mixed order
CREATE INDEX idx_orders_mixed
ON orders(customer_id ASC, order_date DESC);
```

### Visual Representation

```
┌─────────────────────────────────────────────────────────┐
│           NON-CLUSTERED INDEX STRUCTURE                  │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  Index Structure:                                       │
│         ┌──────────┐                                    │
│         │  Root    │                                    │
│         └────┬─────┘                                    │
│         ┌────┴────┐                                     │
│    ┌────┴───┐ ┌──┴────┐                                │
│    │Branch 1│ │Branch2│                                │
│    └────┬───┘ └──┬────┘                                │
│         │        │                                      │
│  Leaf Level:                                            │
│    ┌────┴────────┴────┐                                │
│    │ Index Key | RID  │  ← Row Identifier/Pointer     │
│    │ Alice     | 0x1  │                                │
│    │ Bob       | 0x2  │                                │
│    │ Carol     | 0x3  │                                │
│    └─────────────┬────┘                                │
│                  │                                      │
│                  ▼                                      │
│  Data Pages:                                            │
│    ┌──────────────────┐                                │
│    │ Actual Data Rows │  ← Separate from index        │
│    │ (Any order)      │                                │
│    └──────────────────┘                                │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## Unique Indexes

A **Unique Index** ensures that all values in the indexed column(s) are distinct.

### Example 1: Create Unique Index

```sql
-- Single column unique index
CREATE UNIQUE INDEX idx_employee_email
ON employees(email);

-- Composite unique index
CREATE UNIQUE INDEX idx_employee_code
ON employees(department, employee_id);
```

### Example 2: Unique Index vs UNIQUE Constraint

```sql
-- UNIQUE constraint (creates unique index automatically)
ALTER TABLE employees
ADD CONSTRAINT uq_email UNIQUE (email);

-- Explicit unique index (more control)
CREATE UNIQUE INDEX idx_email
ON employees(email);
```

### Example 3: Unique Index with NULL

```sql
-- MySQL: Multiple NULLs allowed in unique index
CREATE UNIQUE INDEX idx_phone
ON employees(phone);  -- Multiple NULL values OK

-- SQL Server: Filtered unique index to exclude NULLs
CREATE UNIQUE INDEX idx_phone
ON employees(phone)
WHERE phone IS NOT NULL;
```

### Example 4: Unique Composite Index

```sql
-- Ensure combination is unique
CREATE UNIQUE INDEX idx_order_product
ON order_items(order_id, product_id);

-- Allows: (1, 100), (1, 101), (2, 100)
-- Prevents: (1, 100), (1, 100)
```

---

## Composite Indexes

A **Composite Index** (or **Multi-Column Index**) includes multiple columns.

### Column Order Matters

```
┌──────────────────────────────────────────────────────────┐
│              COMPOSITE INDEX COLUMN ORDER                 │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  Index: (last_name, first_name, city)                    │
│                                                           │
│  ✅ Can Use Index:                                       │
│     WHERE last_name = 'Smith'                            │
│     WHERE last_name = 'Smith' AND first_name = 'John'    │
│     WHERE last_name = 'Smith' AND first_name = 'John'    │
│           AND city = 'NYC'                               │
│                                                           │
│  ⚠️ Partial Use:                                         │
│     WHERE last_name = 'Smith' AND city = 'NYC'           │
│     (Uses last_name only)                                │
│                                                           │
│  ❌ Cannot Use Index:                                    │
│     WHERE first_name = 'John'                            │
│     WHERE city = 'NYC'                                   │
│     WHERE first_name = 'John' AND city = 'NYC'           │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Example 1: Basic Composite Index

```sql
-- Create composite index
CREATE INDEX idx_employee_dept_salary
ON employees(department, salary);

-- Efficient queries
SELECT * FROM employees
WHERE department = 'Sales' AND salary > 50000;

SELECT * FROM employees
WHERE department = 'Sales';  -- Uses index

-- Less efficient
SELECT * FROM employees
WHERE salary > 50000;  -- Cannot use index efficiently
```

### Example 2: Optimal Column Order

```sql
-- ✅ Good: Most selective column first
CREATE INDEX idx_orders_status_date
ON orders(status, order_date);
-- If status has few distinct values (pending, shipped, delivered)
-- and order_date has many distinct values

-- ✅ Better: More selective column first
CREATE INDEX idx_orders_date_status
ON orders(order_date, status);
-- If queries often filter by date range first
```

### Example 3: Covering Composite Index

```sql
-- Index covers entire query
CREATE INDEX idx_employee_dept_salary_name
ON employees(department, salary, first_name, last_name);

-- This query uses index only (no table lookup)
SELECT first_name, last_name, salary
FROM employees
WHERE department = 'Sales' AND salary > 60000;
```

### Example 4: Multiple Composite Indexes

```sql
-- Different access patterns need different indexes
CREATE INDEX idx_orders_customer_date
ON orders(customer_id, order_date);

CREATE INDEX idx_orders_date_status
ON orders(order_date, status);

CREATE INDEX idx_orders_status_amount
ON orders(status, total_amount);
```

---

## Covering Indexes

A **Covering Index** includes all columns needed by a query, eliminating the need to access the table.

### Example 1: Create Covering Index

```sql
-- Query that needs covering
SELECT first_name, last_name, salary
FROM employees
WHERE department = 'Sales';

-- Create covering index
CREATE INDEX idx_employee_dept_covering
ON employees(department, first_name, last_name, salary);

-- Or use INCLUDE clause (SQL Server)
CREATE INDEX idx_employee_dept_covering
ON employees(department)
INCLUDE (first_name, last_name, salary);
```

### Example 2: Verify Index Coverage

```sql
-- Check execution plan
EXPLAIN SELECT first_name, last_name, salary
FROM employees
WHERE department = 'Sales';

-- Look for "Using index" in Extra column (MySQL)
-- Or "Index Seek" without "Key Lookup" (SQL Server)
```

### Example 3: Covering Index for Joins

```sql
-- Query with join
SELECT o.order_id, o.order_date, o.total_amount
FROM orders o
WHERE o.customer_id = 123 AND o.status = 'Completed';

-- Covering index
CREATE INDEX idx_orders_covering
ON orders(customer_id, status, order_id, order_date, total_amount);
```

### Example 4: Trade-offs

```sql
-- ❌ Bad: Too many included columns
CREATE INDEX idx_employee_everything
ON employees(department)
INCLUDE (first_name, last_name, email, phone, salary, 
         hire_date, city, state, zip_code);
-- Index becomes too large, slower writes

-- ✅ Good: Only frequently queried columns
CREATE INDEX idx_employee_essential
ON employees(department)
INCLUDE (first_name, last_name, salary);
```

---

## Full-Text Indexes

**Full-Text Indexes** enable efficient text searching in large text columns.

### Example 1: Create Full-Text Index (MySQL)

```sql
-- Create full-text index
CREATE FULLTEXT INDEX idx_product_description
ON products(description);

-- Or add to existing table
ALTER TABLE products
ADD FULLTEXT INDEX idx_product_search (product_name, description);
```

### Example 2: Full-Text Search Queries

```sql
-- Natural language search
SELECT product_id, product_name, description
FROM products
WHERE MATCH(description) AGAINST('laptop computer');

-- Boolean mode search
SELECT product_id, product_name
FROM products
WHERE MATCH(product_name, description) 
AGAINST('+laptop -refurbished' IN BOOLEAN MODE);

-- With relevance score
SELECT 
    product_id,
    product_name,
    MATCH(description) AGAINST('laptop') AS relevance
FROM products
WHERE MATCH(description) AGAINST('laptop')
ORDER BY relevance DESC;
```

### Example 3: Full-Text Index (SQL Server)

```sql
-- Create full-text catalog
CREATE FULLTEXT CATALOG ft_catalog AS DEFAULT;

-- Create full-text index
CREATE FULLTEXT INDEX ON products(description)
KEY INDEX PK_products
ON ft_catalog;

-- Search
SELECT product_id, product_name
FROM products
WHERE CONTAINS(description, 'laptop');

-- Proximity search
SELECT product_id, product_name
FROM products
WHERE CONTAINS(description, 'NEAR((laptop, computer), 5)');
```

### Example 4: Full-Text Index (PostgreSQL)

```sql
-- Add tsvector column
ALTER TABLE products
ADD COLUMN description_tsv tsvector;

-- Create GIN index
CREATE INDEX idx_product_description_fts
ON products USING GIN(description_tsv);

-- Update tsvector column
UPDATE products
SET description_tsv = to_tsvector('english', description);

-- Search
SELECT product_id, product_name
FROM products
WHERE description_tsv @@ to_tsquery('english', 'laptop & computer');
```

---

## Partial Indexes

**Partial Indexes** (or **Filtered Indexes**) index only a subset of rows.

### Example 1: Partial Index (PostgreSQL)

```sql
-- Index only active orders
CREATE INDEX idx_active_orders
ON orders(order_date)
WHERE status = 'Active';

-- Index only recent orders
CREATE INDEX idx_recent_orders
ON orders(customer_id, order_date)
WHERE order_date >= '2023-01-01';
```

### Example 2: Filtered Index (SQL Server)

```sql
-- Index only non-null values
CREATE INDEX idx_employee_phone
ON employees(phone)
WHERE phone IS NOT NULL;

-- Index only high-value orders
CREATE INDEX idx_high_value_orders
ON orders(customer_id, order_date)
WHERE total_amount > 1000;
```

### Example 3: Benefits of Partial Indexes

```sql
-- Without partial index: Large index on all rows
CREATE INDEX idx_orders_status ON orders(status);
-- Index size: 100MB for 10 million rows

-- With partial index: Smaller index on subset
CREATE INDEX idx_pending_orders ON orders(order_date)
WHERE status = 'Pending';
-- Index size: 5MB for 500,000 pending orders

-- Query benefits from smaller index
SELECT * FROM orders
WHERE status = 'Pending' AND order_date > '2023-01-01';
```

---

## Index Maintenance

Regular maintenance ensures indexes remain efficient.

### Example 1: Rebuild Indexes

```sql
-- MySQL: Rebuild table and indexes
ALTER TABLE employees ENGINE=InnoDB;

-- Or optimize table
OPTIMIZE TABLE employees;

-- SQL Server: Rebuild index
ALTER INDEX idx_employee_lastname ON employees REBUILD;

-- Rebuild all indexes on table
ALTER INDEX ALL ON employees REBUILD;

-- PostgreSQL: Reindex
REINDEX TABLE employees;
REINDEX INDEX idx_employee_lastname;
```

### Example 2: Reorganize Indexes

```sql
-- SQL Server: Reorganize (online operation)
ALTER INDEX idx_employee_lastname ON employees REORGANIZE;

-- Reorganize all indexes
ALTER INDEX ALL ON employees REORGANIZE;
```

### Example 3: Update Statistics

```sql
-- MySQL: Analyze table
ANALYZE TABLE employees;

-- SQL Server: Update statistics
UPDATE STATISTICS employees;

-- Update specific index statistics
UPDATE STATISTICS employees idx_employee_lastname;

-- PostgreSQL: Analyze
ANALYZE employees;
ANALYZE VERBOSE employees;
```

### Example 4: Check Index Fragmentation

```sql
-- SQL Server: Check fragmentation
SELECT 
    OBJECT_NAME(ips.object_id) AS TableName,
    i.name AS IndexName,
    ips.index_type_desc,
    ips.avg_fragmentation_in_percent,
    ips.page_count
FROM sys.dm_db_index_physical_stats(
    DB_ID(), NULL, NULL, NULL, 'DETAILED'
) ips
INNER JOIN sys.indexes i 
    ON ips.object_id = i.object_id 
    AND ips.index_id = i.index_id
WHERE ips.avg_fragmentation_in_percent > 10
ORDER BY ips.avg_fragmentation_in_percent DESC;
```

### Example 5: Automated Maintenance

```sql
-- SQL Server: Maintenance plan
-- Rebuild if fragmentation > 30%
-- Reorganize if fragmentation 10-30%
IF @fragmentation > 30
    ALTER INDEX @indexName ON @tableName REBUILD;
ELSE IF @fragmentation > 10
    ALTER INDEX @indexName ON @tableName REORGANIZE;

-- MySQL: Event scheduler
CREATE EVENT maintain_indexes
ON SCHEDULE EVERY 1 WEEK
DO
    CALL sp_maintain_all_indexes();
```

---

## Performance Considerations

### Example 1: Analyze Query Performance

```sql
-- MySQL: Explain query
EXPLAIN SELECT * FROM employees
WHERE department = 'Sales' AND salary > 60000;

-- Look for:
-- - type: Should be 'ref' or 'range', not 'ALL'
-- - key: Index being used
-- - rows: Estimated rows scanned

-- SQL Server: Execution plan
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT * FROM employees
WHERE department = 'Sales' AND salary > 60000;

-- PostgreSQL: Explain analyze
EXPLAIN ANALYZE
SELECT * FROM employees
WHERE department = 'Sales' AND salary > 60000;
```

### Example 2: Index Usage Statistics

```sql
-- SQL Server: Index usage stats
SELECT 
    OBJECT_NAME(s.object_id) AS TableName,
    i.name AS IndexName,
    s.user_seeks,
    s.user_scans,
    s.user_lookups,
    s.user_updates,
    s.last_user_seek,
    s.last_user_scan
FROM sys.dm_db_index_usage_stats s
INNER JOIN sys.indexes i 
    ON s.object_id = i.object_id 
    AND s.index_id = i.index_id
WHERE OBJECT_NAME(s.object_id) = 'employees';

-- MySQL: Index statistics
SELECT 
    TABLE_NAME,
    INDEX_NAME,
    SEQ_IN_INDEX,
    COLUMN_NAME,
    CARDINALITY
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = 'your_database'
AND TABLE_NAME = 'employees';
```

### Example 3: Missing Index Suggestions

```sql
-- SQL Server: Missing index recommendations
SELECT 
    migs.avg_user_impact,
    migs.avg_total_user_cost,
    migs.user_seeks,
    migs.user_scans,
    mid.statement AS TableName,
    mid.equality_columns,
    mid.inequality_columns,
    mid.included_columns
FROM sys.dm_db_missing_index_groups mig
INNER JOIN sys.dm_db_missing_index_group_stats migs 
    ON mig.index_group_handle = migs.group_handle
INNER JOIN sys.dm_db_missing_index_details mid 
    ON mig.index_handle = mid.index_handle
ORDER BY migs.avg_user_impact DESC;
```

### Example 4: Index Size Analysis

```sql
-- SQL Server: Index sizes
SELECT 
    OBJECT_NAME(i.object_id) AS TableName,
    i.name AS IndexName,
    i.type_desc AS IndexType,
    SUM(ps.used_page_count) * 8 / 1024 AS IndexSizeMB,
    SUM(ps.row_count) AS RowCount
FROM sys.indexes i
INNER JOIN sys.dm_db_partition_stats ps 
    ON i.object_id = ps.object_id 
    AND i.index_id = ps.index_id
WHERE OBJECT_NAME(i.object_id) = 'employees'
GROUP BY i.object_id, i.name, i.type_desc
ORDER BY IndexSizeMB DESC;

-- MySQL: Table and index sizes
SELECT 
    TABLE_NAME,
    ROUND(DATA_LENGTH / 1024 / 1024, 2) AS DataSizeMB,
    ROUND(INDEX_LENGTH / 1024 / 1024, 2) AS IndexSizeMB,
    ROUND((DATA_LENGTH + INDEX_LENGTH) / 1024 / 1024, 2) AS TotalSizeMB
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'your_database'
AND TABLE_NAME = 'employees';
```

---

## Best Practices

### 1. Index Columns Used in WHERE Clauses

```sql
-- ✅ Good: Index frequently filtered columns
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_date ON orders(order_date);

-- Query benefits
SELECT * FROM orders WHERE status = 'Pending';
SELECT * FROM orders WHERE order_date > '2023-01-01';
```

### 2. Index Foreign Keys

```sql
-- ✅ Good: Index all foreign keys
CREATE INDEX idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_order_items_order ON order_items(order_id);
CREATE INDEX idx_order_items_product ON order_items(product_id);

-- Improves join performance
SELECT o.*, c.first_name
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id;
```

### 3. Use Composite Indexes Wisely

```sql
-- ✅ Good: Composite index for common query pattern
CREATE INDEX idx_orders_customer_date_status
ON orders(customer_id, order_date, status);

-- Supports these queries efficiently:
-- WHERE customer_id = ?
-- WHERE customer_id = ? AND order_date = ?
-- WHERE customer_id = ? AND order_date = ? AND status = ?

-- ❌ Bad: Separate indexes for each column
CREATE INDEX idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_orders_date ON orders(order_date);
CREATE INDEX idx_orders_status ON orders(status);
-- Less efficient for combined queries
```

### 4. Don't Over-Index

```sql
-- ❌ Bad: Too many indexes
CREATE INDEX idx1 ON employees(first_name);
CREATE INDEX idx2 ON employees(last_name);
CREATE INDEX idx3 ON employees(email);
CREATE INDEX idx4 ON employees(department);
CREATE INDEX idx5 ON employees(salary);
CREATE INDEX idx6 ON employees(hire_date);
CREATE INDEX idx7 ON employees(city);
CREATE INDEX idx8 ON employees(state);
-- Slows down INSERT/UPDATE/DELETE

-- ✅ Good: Strategic indexes based on query patterns
CREATE INDEX idx_employee_name ON employees(last_name, first_name);
CREATE INDEX idx_employee_dept_salary ON employees(department, salary);
CREATE INDEX idx_employee_location ON employees(state, city);
```

### 5. Consider Index Selectivity

```sql
-- ❌ Bad: Index on low-selectivity column
CREATE INDEX idx_employee_gender ON employees(gender);
-- Only 2-3 distinct values, not selective

-- ✅ Good: Index on high-selectivity column
CREATE INDEX idx_employee_email ON employees(email);
-- Unique values, highly selective

-- ⚠️ Consider: Partial index for low-selectivity
CREATE INDEX idx_active_employees ON employees(employee_id)
WHERE is_active = TRUE;
```

### 6. Monitor and Maintain Indexes

```sql
-- ✅ Good: Regular maintenance schedule
-- Weekly: Rebuild fragmented indexes
-- Daily: Update statistics
-- Monthly: Review unused indexes

-- Identify unused indexes
SELECT 
    OBJECT_NAME(i.object_id) AS TableName,
    i.name AS IndexName,
    i.type_desc
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats s 
    ON i.object_id = s.object_id 
    AND i.index_id = s.index_id
WHERE s.index_id IS NULL
AND i.type_desc != 'HEAP'
AND OBJECT_NAME(i.object_id) NOT LIKE 'sys%';
```

### 7. Use Covering Indexes for Frequent Queries

```sql
-- ✅ Good: Covering index for report query
CREATE INDEX idx_sales_report
ON orders(order_date, status)
INCLUDE (customer_id, total_amount);

-- Query uses index only (no table access)
SELECT customer_id, SUM(total_amount)
FROM orders
WHERE order_date BETWEEN '2023-01-01' AND '2023-12-31'
AND status = 'Completed'
GROUP BY customer_id;
```

### 8. Test Index Impact

```sql
-- ✅ Good: Test before and after
-- Before creating index
EXPLAIN ANALYZE
SELECT * FROM orders WHERE customer_id = 123;
-- Note: execution time, rows scanned

-- Create index
CREATE INDEX idx_orders_customer ON orders(customer_id);

-- After creating index
EXPLAIN ANALYZE
SELECT * FROM orders WHERE customer_id = 123;
-- Compare: should be faster, fewer rows scanned
```

---

## Summary

This section covered:
- ✅ Clustered vs Non-Clustered indexes
- ✅ Unique indexes for data integrity
- ✅ Composite indexes for multiple columns
- ✅ Covering indexes for query optimization
- ✅ Full-text indexes for text search
- ✅ Partial/filtered indexes for subsets
- ✅ Index maintenance and monitoring
- ✅ Performance analysis and optimization
- ✅ Best practices for index design

**Next:** [Stored Procedures](../10-stored-procedures/README.md)

---

[← Back to Main](../README.md) | [Next: Stored Procedures →](../10-stored-procedures/README.md)