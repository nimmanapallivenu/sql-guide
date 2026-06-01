# SQL Subqueries

## Table of Contents
1. [Introduction to Subqueries](#introduction-to-subqueries)
2. [Scalar Subqueries](#scalar-subqueries)
3. [Row Subqueries](#row-subqueries)
4. [Table Subqueries](#table-subqueries)
5. [Correlated Subqueries](#correlated-subqueries)
6. [EXISTS and NOT EXISTS](#exists-and-not-exists)
7. [IN and NOT IN](#in-and-not-in)
8. [ANY and ALL](#any-and-all)
9. [Subqueries in Different Clauses](#subqueries-in-different-clauses)
10. [Performance Considerations](#performance-considerations)
11. [Best Practices](#best-practices)

---

## Introduction to Subqueries

A **subquery** (also called an inner query or nested query) is a query within another SQL query. Subqueries can return different types of results and can be used in various parts of a SQL statement.

```
┌─────────────────────────────────────────────────────────────┐
│                    SUBQUERY TYPES                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  SCALAR       →  Returns single value (one row, one column) │
│  ROW          →  Returns single row (multiple columns)      │
│  TABLE        →  Returns multiple rows and columns          │
│  CORRELATED   →  References outer query (row by row)        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Subquery Execution Flow

```
┌─────────────────────────────────────────────────────────────┐
│              SUBQUERY EXECUTION                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Non-Correlated Subquery:                                   │
│  1. Execute subquery once                                   │
│  2. Use result in outer query                               │
│                                                              │
│  Correlated Subquery:                                       │
│  1. Outer query processes each row                          │
│  2. Subquery executes for each row                          │
│  3. Result used for that row                                │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Sample Tables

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
(105, 3, '2024-03-15', 450.00, 'completed'),
(106, 4, '2024-02-25', 125.00, 'completed');

-- Products table
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    category VARCHAR(50),
    price DECIMAL(10,2),
    stock_quantity INT
);

INSERT INTO products VALUES
(1, 'Laptop', 'Electronics', 999.99, 50),
(2, 'Mouse', 'Electronics', 25.99, 200),
(3, 'Desk', 'Furniture', 299.99, 30),
(4, 'Chair', 'Furniture', 199.99, 45),
(5, 'Monitor', 'Electronics', 349.99, 60);
```

---

## Scalar Subqueries

A **scalar subquery** returns a single value (one row, one column). It can be used anywhere a single value is expected.

### Example 1: Scalar Subquery in SELECT

```sql
-- Get each customer with the average order amount
SELECT 
    customer_id,
    name,
    (SELECT AVG(amount) FROM orders) AS avg_order_amount,
    (SELECT COUNT(*) FROM orders WHERE customer_id = c.customer_id) AS order_count
FROM customers c;

/*
customer_id | name            | avg_order_amount | order_count
------------|-----------------|------------------|------------
1           | John Doe        | 216.75           | 2
2           | Jane Smith      | 216.75           | 1
3           | Bob Johnson     | 216.75           | 2
4           | Alice Williams  | 216.75           | 1
5           | Charlie Brown   | 216.75           | 0
*/
```

### Example 2: Scalar Subquery in WHERE

```sql
-- Find customers who have spent more than the average
SELECT 
    c.customer_id,
    c.name,
    SUM(o.amount) AS total_spent
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
HAVING SUM(o.amount) > (SELECT AVG(amount) FROM orders);

/*
customer_id | name         | total_spent
------------|--------------|------------
1           | John Doe     | 350.00
3           | Bob Johnson  | 750.00
*/
```

### Example 3: Scalar Subquery for Comparison

```sql
-- Find products priced above average
SELECT 
    product_id,
    product_name,
    price,
    (SELECT AVG(price) FROM products) AS avg_price,
    price - (SELECT AVG(price) FROM products) AS price_difference
FROM products
WHERE price > (SELECT AVG(price) FROM products)
ORDER BY price DESC;

/*
product_id | product_name | price   | avg_price | price_difference
-----------|--------------|---------|-----------|------------------
1          | Laptop       | 999.99  | 375.19    | 624.80
5          | Monitor      | 349.99  | 375.19    | -25.20
*/
```

### Example 4: Scalar Subquery in UPDATE

```sql
-- Update product prices based on category average
UPDATE products
SET price = price * 1.1
WHERE price < (
    SELECT AVG(price) 
    FROM products p2 
    WHERE p2.category = products.category
);
```

### Example 5: Scalar Subquery with MAX/MIN

```sql
-- Find the most expensive product in each category
SELECT 
    product_id,
    product_name,
    category,
    price
FROM products p1
WHERE price = (
    SELECT MAX(price)
    FROM products p2
    WHERE p2.category = p1.category
);

/*
product_id | product_name | category    | price
-----------|--------------|-------------|--------
1          | Laptop       | Electronics | 999.99
3          | Desk         | Furniture   | 299.99
*/
```

---

## Row Subqueries

A **row subquery** returns a single row with multiple columns.

### Example 1: Row Subquery Comparison

```sql
-- Find products with the same price and category as product_id 2
SELECT 
    product_id,
    product_name,
    category,
    price
FROM products
WHERE (category, price) = (
    SELECT category, price
    FROM products
    WHERE product_id = 2
);
```

### Example 2: Row Subquery in WHERE

```sql
-- Find customers in the same city and country as customer_id 1
SELECT 
    customer_id,
    name,
    city,
    country
FROM customers
WHERE (city, country) = (
    SELECT city, country
    FROM customers
    WHERE customer_id = 1
)
AND customer_id != 1;
```

### Example 3: Row Subquery with IN

```sql
-- Find orders with the same date and status as specific orders
SELECT 
    order_id,
    customer_id,
    order_date,
    status
FROM orders
WHERE (order_date, status) IN (
    SELECT order_date, status
    FROM orders
    WHERE customer_id = 1
);
```

---

## Table Subqueries

A **table subquery** returns multiple rows and columns. Often used with IN, EXISTS, or as a derived table.

### Example 1: Table Subquery with IN

```sql
-- Find customers who have placed orders
SELECT 
    customer_id,
    name,
    city
FROM customers
WHERE customer_id IN (
    SELECT DISTINCT customer_id
    FROM orders
);

/*
customer_id | name            | city
------------|-----------------|-------------
1           | John Doe        | New York
2           | Jane Smith      | Los Angeles
3           | Bob Johnson     | Chicago
4           | Alice Williams  | Houston
*/
```

### Example 2: Derived Table (Inline View)

```sql
-- Get customer order statistics
SELECT 
    c.name,
    order_stats.order_count,
    order_stats.total_spent,
    order_stats.avg_order
FROM customers c
INNER JOIN (
    SELECT 
        customer_id,
        COUNT(*) AS order_count,
        SUM(amount) AS total_spent,
        AVG(amount) AS avg_order
    FROM orders
    GROUP BY customer_id
) AS order_stats ON c.customer_id = order_stats.customer_id
ORDER BY order_stats.total_spent DESC;

/*
name         | order_count | total_spent | avg_order
-------------|-------------|-------------|----------
Bob Johnson  | 2           | 750.00      | 375.00
John Doe     | 2           | 350.00      | 175.00
Alice Williams| 1          | 125.00      | 125.00
Jane Smith   | 1           | 75.50       | 75.50
*/
```

### Example 3: Multiple Derived Tables

```sql
-- Compare customer spending to category averages
SELECT 
    c.name,
    customer_totals.total_spent,
    category_avg.avg_category_spending
FROM customers c
INNER JOIN (
    SELECT customer_id, SUM(amount) AS total_spent
    FROM orders
    GROUP BY customer_id
) AS customer_totals ON c.customer_id = customer_totals.customer_id
CROSS JOIN (
    SELECT AVG(amount) AS avg_category_spending
    FROM orders
) AS category_avg
WHERE customer_totals.total_spent > category_avg.avg_category_spending;
```

### Example 4: Subquery in FROM with JOIN

```sql
-- Get top spending customers with their latest order
SELECT 
    c.name,
    top_customers.total_spent,
    latest_orders.latest_order_date,
    latest_orders.latest_amount
FROM customers c
INNER JOIN (
    SELECT customer_id, SUM(amount) AS total_spent
    FROM orders
    GROUP BY customer_id
    HAVING SUM(amount) > 200
) AS top_customers ON c.customer_id = top_customers.customer_id
INNER JOIN (
    SELECT 
        customer_id,
        MAX(order_date) AS latest_order_date,
        amount AS latest_amount
    FROM orders o1
    WHERE order_date = (
        SELECT MAX(order_date)
        FROM orders o2
        WHERE o2.customer_id = o1.customer_id
    )
    GROUP BY customer_id, amount
) AS latest_orders ON c.customer_id = latest_orders.customer_id;
```

---

## Correlated Subqueries

A **correlated subquery** references columns from the outer query. It is executed once for each row processed by the outer query.

### Execution Flow

```
┌─────────────────────────────────────────────────────────────┐
│         CORRELATED SUBQUERY EXECUTION                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  For each row in outer query:                               │
│    1. Pass values to subquery                               │
│    2. Execute subquery with those values                    │
│    3. Use result for current row                            │
│    4. Move to next row                                      │
│                                                              │
│  Note: Can be slower than non-correlated subqueries         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Example 1: Basic Correlated Subquery

```sql
-- Find customers who have above-average spending
SELECT 
    c.customer_id,
    c.name,
    (SELECT SUM(amount) 
     FROM orders o 
     WHERE o.customer_id = c.customer_id) AS total_spent
FROM customers c
WHERE (
    SELECT SUM(amount) 
    FROM orders o 
    WHERE o.customer_id = c.customer_id
) > (
    SELECT AVG(total) 
    FROM (
        SELECT SUM(amount) AS total 
        FROM orders 
        GROUP BY customer_id
    ) AS customer_totals
);
```

### Example 2: Correlated Subquery with Comparison

```sql
-- Find products that are more expensive than the average in their category
SELECT 
    p1.product_id,
    p1.product_name,
    p1.category,
    p1.price,
    (SELECT AVG(price) 
     FROM products p2 
     WHERE p2.category = p1.category) AS category_avg_price
FROM products p1
WHERE p1.price > (
    SELECT AVG(price)
    FROM products p2
    WHERE p2.category = p1.category
);

/*
product_id | product_name | category    | price   | category_avg_price
-----------|--------------|-------------|---------|-------------------
1          | Laptop       | Electronics | 999.99  | 458.66
3          | Desk         | Furniture   | 299.99  | 249.99
*/
```

### Example 3: Correlated Subquery in SELECT

```sql
-- Show each customer with their order count and total spent
SELECT 
    c.customer_id,
    c.name,
    c.city,
    (SELECT COUNT(*) 
     FROM orders o 
     WHERE o.customer_id = c.customer_id) AS order_count,
    (SELECT COALESCE(SUM(amount), 0) 
     FROM orders o 
     WHERE o.customer_id = c.customer_id) AS total_spent,
    (SELECT MAX(order_date) 
     FROM orders o 
     WHERE o.customer_id = c.customer_id) AS last_order_date
FROM customers c
ORDER BY total_spent DESC;
```

### Example 4: Correlated Subquery for Ranking

```sql
-- Rank products within their category by price
SELECT 
    p1.product_id,
    p1.product_name,
    p1.category,
    p1.price,
    (SELECT COUNT(*) 
     FROM products p2 
     WHERE p2.category = p1.category 
       AND p2.price >= p1.price) AS price_rank_in_category
FROM products p1
ORDER BY p1.category, price_rank_in_category;
```

### Example 5: Correlated Subquery with UPDATE

```sql
-- Update stock quantity based on category average
UPDATE products p1
SET stock_quantity = (
    SELECT AVG(stock_quantity)
    FROM products p2
    WHERE p2.category = p1.category
)
WHERE stock_quantity < (
    SELECT AVG(stock_quantity)
    FROM products p2
    WHERE p2.category = p1.category
);
```

---

## EXISTS and NOT EXISTS

**EXISTS** returns TRUE if the subquery returns at least one row. **NOT EXISTS** returns TRUE if the subquery returns no rows.

### Characteristics
- ✅ Returns TRUE or FALSE (boolean)
- ✅ Stops execution once first row is found
- ✅ More efficient than IN for large datasets
- ✅ Can handle NULL values better than IN

### Example 1: Basic EXISTS

```sql
-- Find customers who have placed orders
SELECT 
    c.customer_id,
    c.name,
    c.city
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);

/*
customer_id | name            | city
------------|-----------------|-------------
1           | John Doe        | New York
2           | Jane Smith      | Los Angeles
3           | Bob Johnson     | Chicago
4           | Alice Williams  | Houston
*/
```

### Example 2: NOT EXISTS

```sql
-- Find customers who have NOT placed any orders
SELECT 
    c.customer_id,
    c.name,
    c.city
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);

/*
customer_id | name          | city
------------|---------------|--------
5           | Charlie Brown | Phoenix
*/
```

### Example 3: EXISTS with Multiple Conditions

```sql
-- Find customers who have placed orders over $200
SELECT 
    c.customer_id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
      AND o.amount > 200
);

/*
customer_id | name
------------|-------------
3           | Bob Johnson
*/
```

### Example 4: EXISTS vs IN Performance

```sql
-- EXISTS (generally faster for large datasets)
SELECT c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);

-- IN (can be slower with large subquery results)
SELECT c.name
FROM customers c
WHERE c.customer_id IN (
    SELECT customer_id
    FROM orders
);

-- Both return same results, but EXISTS stops at first match
```

### Example 5: NOT EXISTS for Anti-Join

```sql
-- Find products that have never been ordered
SELECT 
    p.product_id,
    p.product_name,
    p.category,
    p.price
FROM products p
WHERE NOT EXISTS (
    SELECT 1
    FROM order_details od
    WHERE od.product_id = p.product_id
);
```

### Example 6: EXISTS with Complex Conditions

```sql
-- Find customers who have ordered from multiple categories
SELECT 
    c.customer_id,
    c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    INNER JOIN order_details od ON o.order_id = od.order_id
    INNER JOIN products p ON od.product_id = p.product_id
    WHERE o.customer_id = c.customer_id
    GROUP BY o.customer_id
    HAVING COUNT(DISTINCT p.category) > 1
);
```

---

## IN and NOT IN

**IN** checks if a value matches any value in a list or subquery. **NOT IN** checks if a value doesn't match any value.

### Example 1: Basic IN with Subquery

```sql
-- Find customers who have placed orders
SELECT 
    customer_id,
    name,
    city
FROM customers
WHERE customer_id IN (
    SELECT DISTINCT customer_id
    FROM orders
);
```

### Example 2: NOT IN

```sql
-- Find customers who have NOT placed orders
SELECT 
    customer_id,
    name,
    city
FROM customers
WHERE customer_id NOT IN (
    SELECT customer_id
    FROM orders
    WHERE customer_id IS NOT NULL  -- Important for NOT IN!
);

/*
customer_id | name          | city
------------|---------------|--------
5           | Charlie Brown | Phoenix
*/
```

### Example 3: IN with Multiple Columns

```sql
-- Find orders with same date and status as completed orders
SELECT 
    order_id,
    customer_id,
    order_date,
    status
FROM orders
WHERE (order_date, status) IN (
    SELECT order_date, status
    FROM orders
    WHERE status = 'completed'
);
```

### Example 4: IN vs EXISTS

```sql
-- IN: Returns all matching values
SELECT c.name
FROM customers c
WHERE c.customer_id IN (
    SELECT customer_id
    FROM orders
    WHERE amount > 100
);

-- EXISTS: Stops at first match (more efficient)
SELECT c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
      AND o.amount > 100
);
```

### Example 5: NOT IN with NULL Handling

```sql
-- ❌ PROBLEM: NOT IN with NULL returns no results
SELECT name
FROM customers
WHERE customer_id NOT IN (
    SELECT customer_id FROM orders  -- If any NULL, returns nothing!
);

-- ✅ SOLUTION: Filter out NULLs
SELECT name
FROM customers
WHERE customer_id NOT IN (
    SELECT customer_id 
    FROM orders 
    WHERE customer_id IS NOT NULL
);

-- ✅ BETTER: Use NOT EXISTS (handles NULLs correctly)
SELECT name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

---

## ANY and ALL

**ANY** (or **SOME**) compares a value to any value in a list. **ALL** compares a value to all values in a list.

### Operators with ANY/ALL
- `= ANY` is equivalent to `IN`
- `!= ALL` is equivalent to `NOT IN`
- `> ANY` means greater than the minimum
- `< ANY` means less than the maximum
- `> ALL` means greater than the maximum
- `< ALL` means less than the minimum

### Example 1: ANY with Comparison

```sql
-- Find products more expensive than ANY Electronics product
SELECT 
    product_id,
    product_name,
    category,
    price
FROM products
WHERE price > ANY (
    SELECT price
    FROM products
    WHERE category = 'Electronics'
)
AND category != 'Electronics';

-- Equivalent to: price > MIN(Electronics prices)
```

### Example 2: ALL with Comparison

```sql
-- Find products more expensive than ALL Furniture products
SELECT 
    product_id,
    product_name,
    category,
    price
FROM products
WHERE price > ALL (
    SELECT price
    FROM products
    WHERE category = 'Furniture'
);

-- Equivalent to: price > MAX(Furniture prices)
/*
product_id | product_name | category    | price
-----------|--------------|-------------|--------
1          | Laptop       | Electronics | 999.99
5          | Monitor      | Electronics | 349.99
*/
```

### Example 3: = ANY (same as IN)

```sql
-- These are equivalent:

-- Using = ANY
SELECT name
FROM customers
WHERE customer_id = ANY (
    SELECT customer_id FROM orders
);

-- Using IN
SELECT name
FROM customers
WHERE customer_id IN (
    SELECT customer_id FROM orders
);
```

### Example 4: != ALL (same as NOT IN)

```sql
-- These are equivalent:

-- Using != ALL
SELECT name
FROM customers
WHERE customer_id != ALL (
    SELECT customer_id FROM orders WHERE customer_id IS NOT NULL
);

-- Using NOT IN
SELECT name
FROM customers
WHERE customer_id NOT IN (
    SELECT customer_id FROM orders WHERE customer_id IS NOT NULL
);
```

### Example 5: Complex ANY/ALL

```sql
-- Find customers who spent more than any order from customer 1
SELECT 
    c.customer_id,
    c.name,
    SUM(o.amount) AS total_spent
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
HAVING SUM(o.amount) > ANY (
    SELECT amount
    FROM orders
    WHERE customer_id = 1
);

-- Find customers who spent more than all orders from customer 2
SELECT 
    c.customer_id,
    c.name,
    SUM(o.amount) AS total_spent
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
HAVING SUM(o.amount) > ALL (
    SELECT amount
    FROM orders
    WHERE customer_id = 2
);
```

---

## Subqueries in Different Clauses

### Example 1: Subquery in SELECT Clause

```sql
-- Calculate percentage of total for each order
SELECT 
    order_id,
    customer_id,
    amount,
    (SELECT SUM(amount) FROM orders) AS total_all_orders,
    ROUND(amount / (SELECT SUM(amount) FROM orders) * 100, 2) AS percentage_of_total
FROM orders
ORDER BY amount DESC;
```

### Example 2: Subquery in FROM Clause

```sql
-- Use subquery as a derived table
SELECT 
    category,
    AVG(price) AS avg_price,
    COUNT(*) AS product_count
FROM (
    SELECT 
        product_name,
        category,
        price
    FROM products
    WHERE price > 50
) AS expensive_products
GROUP BY category;
```

### Example 3: Subquery in WHERE Clause

```sql
-- Multiple subqueries in WHERE
SELECT 
    product_id,
    product_name,
    price
FROM products
WHERE price > (SELECT AVG(price) FROM products)
  AND category IN (SELECT DISTINCT category FROM products WHERE price > 100)
  AND stock_quantity > (SELECT AVG(stock_quantity) FROM products);
```

### Example 4: Subquery in HAVING Clause

```sql
-- Filter groups using subquery
SELECT 
    c.customer_id,
    c.name,
    COUNT(o.order_id) AS order_count,
    SUM(o.amount) AS total_spent
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name
HAVING SUM(o.amount) > (
    SELECT AVG(customer_total)
    FROM (
        SELECT SUM(amount) AS customer_total
        FROM orders
        GROUP BY customer_id
    ) AS totals
);
```

### Example 5: Subquery in ORDER BY

```sql
-- Order by subquery result
SELECT 
    c.customer_id,
    c.name,
    c.city
FROM customers c
ORDER BY (
    SELECT COUNT(*)
    FROM orders o
    WHERE o.customer_id = c.customer_id
) DESC;
```

### Example 6: Subquery in INSERT

```sql
-- Insert data from subquery
INSERT INTO customer_summary (customer_id, total_orders, total_spent)
SELECT 
    customer_id,
    COUNT(*) AS total_orders,
    SUM(amount) AS total_spent
FROM orders
GROUP BY customer_id;
```

### Example 7: Subquery in UPDATE

```sql
-- Update based on subquery
UPDATE products
SET price = price * 1.1
WHERE category IN (
    SELECT category
    FROM products
    GROUP BY category
    HAVING AVG(price) < 200
);
```

### Example 8: Subquery in DELETE

```sql
-- Delete based on subquery
DELETE FROM orders
WHERE customer_id IN (
    SELECT customer_id
    FROM customers
    WHERE city = 'Phoenix'
      AND NOT EXISTS (
          SELECT 1
          FROM orders o
          WHERE o.customer_id = customers.customer_id
            AND o.order_date > DATE_SUB(CURDATE(), INTERVAL 1 YEAR)
      )
);
```

---

## Performance Considerations

### Subquery Performance Tips

```
┌─────────────────────────────────────────────────────────────┐
│           SUBQUERY PERFORMANCE TIPS                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Use EXISTS instead of IN for large datasets             │
│  2. Avoid correlated subqueries when possible               │
│  3. Consider JOINs as alternative to subqueries             │
│  4. Index columns used in subquery conditions               │
│  5. Use LIMIT in subqueries when appropriate                │
│  6. Avoid subqueries in SELECT for each row                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Example 1: EXISTS vs IN

```sql
-- ✅ BETTER: EXISTS (stops at first match)
SELECT c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);

-- ❌ SLOWER: IN (processes all results)
SELECT c.name
FROM customers c
WHERE c.customer_id IN (
    SELECT customer_id
    FROM orders
);
```

### Example 2: JOIN vs Correlated Subquery

```sql
-- ❌ SLOWER: Correlated subquery (executes for each row)
SELECT 
    c.customer_id,
    c.name,
    (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.customer_id) AS order_count
FROM customers c;

-- ✅ FASTER: JOIN with GROUP BY
SELECT 
    c.customer_id,
    c.name,
    COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name;
```

### Example 3: Derived Table vs Multiple Subqueries

```sql
-- ❌ SLOWER: Multiple subqueries
SELECT 
    c.customer_id,
    c.name,
    (SELECT COUNT(*) FROM orders WHERE customer_id = c.customer_id) AS order_count,
    (SELECT SUM(amount) FROM orders WHERE customer_id = c.customer_id) AS total_spent,
    (SELECT AVG(amount) FROM orders WHERE customer_id = c.customer_id) AS avg_order
FROM customers c;

-- ✅ FASTER: Single derived table
SELECT 
    c.customer_id,
    c.name,
    COALESCE(o.order_count, 0) AS order_count,
    COALESCE(o.total_spent, 0) AS total_spent,
    COALESCE(o.avg_order, 0) AS avg_order
FROM customers c
LEFT JOIN (
    SELECT 
        customer_id,
        COUNT(*) AS order_count,
        SUM(amount) AS total_spent,
        AVG(amount) AS avg_order
    FROM orders
    GROUP BY customer_id
) o ON c.customer_id = o.customer_id;
```

### Example 4: Index for Subquery Performance

```sql
-- Create indexes on columns used in subqueries
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_orders_amount ON orders(amount);
CREATE INDEX idx_orders_date ON orders(order_date);

-- Now subqueries will be faster
SELECT c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id  -- Uses idx_orders_customer_id
      AND o.amount > 100                  -- Uses idx_orders_amount
);
```

---

## Best Practices

### 1. Use EXISTS Instead of IN for Large Datasets

```sql
-- ✅ GOOD: EXISTS
SELECT c.name
FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);

-- ❌ AVOID: IN with large subquery
SELECT c.name
FROM customers c
WHERE c.customer_id IN (SELECT customer_id FROM orders);
```

### 2. Handle NULLs in NOT IN

```sql
-- ❌ BAD: NOT IN with potential NULLs
SELECT name FROM customers
WHERE customer_id NOT IN (SELECT customer_id FROM orders);

-- ✅ GOOD: Filter NULLs
SELECT name FROM customers
WHERE customer_id NOT IN (
    SELECT customer_id FROM orders WHERE customer_id IS NOT NULL
);

-- ✅ BETTER: Use NOT EXISTS
SELECT name FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);
```

### 3. Avoid Unnecessary Correlated Subqueries

```sql
-- ❌ BAD: Correlated subquery in SELECT
SELECT 
    c.name,
    (SELECT COUNT(*) FROM orders WHERE customer_id = c.customer_id)
FROM customers c;

-- ✅ GOOD: Use JOIN
SELECT c.name, COUNT(o.order_id)
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.name;
```

### 4. Use Appropriate Subquery Type

```sql
-- ✅ GOOD: Scalar subquery for single value
SELECT name, (SELECT AVG(amount) FROM orders) AS avg_order
FROM customers;

-- ✅ GOOD: Table subquery for multiple rows
SELECT name FROM customers
WHERE customer_id IN (SELECT customer_id FROM orders);

-- ✅ GOOD: Correlated when necessary
SELECT p.product_name, p.price
FROM products p
WHERE p.price > (
    SELECT AVG(price) FROM products WHERE category = p.category
);
```

### 5. Consider Materialized Views for Complex Subqueries

```sql
-- If subquery is used frequently, create a view
CREATE VIEW customer_order_summary AS
SELECT 
    customer_id,
    COUNT(*) AS order_count,
    SUM(amount) AS total_spent,
    AVG(amount) AS avg_order
FROM orders
GROUP BY customer_id;

-- Now use the view instead of subquery
SELECT c.name, cos.order_count, cos.total_spent
FROM customers c
LEFT JOIN customer_order_summary cos ON c.customer_id = cos.customer_id;
```

### 6. Use LIMIT in Subqueries When Appropriate

```sql
-- ✅ GOOD: Limit subquery results
SELECT name
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
    ORDER BY order_date DESC
    LIMIT 100
);
```

### 7. Test Subquery Performance

```sql
-- Test with EXPLAIN
EXPLAIN SELECT c.name
FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);

-- Compare with JOIN alternative
EXPLAIN SELECT DISTINCT c.name
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;
```

---

## Summary

This section covered:
- ✅ Scalar subqueries (single value)
- ✅ Row subqueries (single row, multiple columns)
- ✅ Table subqueries (multiple rows and columns)
- ✅ Correlated subqueries (reference outer query)
- ✅ EXISTS and NOT EXISTS operators
- ✅ IN and NOT IN operators
- ✅ ANY and ALL operators
- ✅ Subqueries in different clauses
- ✅ Performance considerations
- ✅ Best practices

**Next:** [Aggregate Functions](../06-aggregate-functions/README.md)

---

[← Back to Joins](../04-joins/README.md) | [Main](../README.md) | [Next: Aggregate Functions →](../06-aggregate-functions/README.md)