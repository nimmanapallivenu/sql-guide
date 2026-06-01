# SQL Window Functions

## Table of Contents
1. [Introduction to Window Functions](#introduction-to-window-functions)
2. [ROW_NUMBER()](#row_number)
3. [RANK() and DENSE_RANK()](#rank-and-dense_rank)
4. [NTILE()](#ntile)
5. [LAG() and LEAD()](#lag-and-lead)
6. [FIRST_VALUE() and LAST_VALUE()](#first_value-and-last_value)
7. [Aggregate Window Functions](#aggregate-window-functions)
8. [PARTITION BY Clause](#partition-by-clause)
9. [ORDER BY in Window Functions](#order-by-in-window-functions)
10. [Frame Specifications](#frame-specifications)
11. [Advanced Window Functions](#advanced-window-functions)
12. [Best Practices](#best-practices)

---

## Introduction to Window Functions

**Window Functions** (also called **Analytic Functions**) perform calculations across a set of rows that are related to the current row, without collapsing the result set like aggregate functions do.

### Key Characteristics

- **Preserve Row Count**: Unlike GROUP BY, window functions don't reduce the number of rows
- **Access to Multiple Rows**: Can reference other rows relative to the current row
- **Partitioning**: Can divide result set into partitions
- **Ordering**: Can specify order within partitions
- **Frames**: Can define a subset of rows within a partition

### Window Function Syntax

```sql
function_name([arguments]) OVER (
    [PARTITION BY partition_expression]
    [ORDER BY sort_expression [ASC|DESC]]
    [frame_specification]
)
```

### Visual Representation

```
┌─────────────────────────────────────────────────────────────┐
│              WINDOW FUNCTION COMPONENTS                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  SELECT column1,                                             │
│         column2,                                             │
│         FUNCTION() OVER (                                    │
│             PARTITION BY column1  ← Divide into groups       │
│             ORDER BY column2      ← Order within groups      │
│             ROWS/RANGE ...        ← Define frame             │
│         ) AS result                                          │
│  FROM table;                                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Sample Tables

```sql
-- Create sample tables for examples
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    department VARCHAR(50),
    salary DECIMAL(10,2),
    hire_date DATE,
    manager_id INT
);

CREATE TABLE sales (
    sale_id INT PRIMARY KEY,
    employee_id INT,
    sale_date DATE,
    amount DECIMAL(10,2),
    product_category VARCHAR(50),
    region VARCHAR(50)
);

-- Insert sample data
INSERT INTO employees VALUES
(1, 'John', 'Doe', 'Sales', 60000, '2020-01-15', NULL),
(2, 'Jane', 'Smith', 'Sales', 65000, '2020-03-20', 1),
(3, 'Bob', 'Johnson', 'Sales', 55000, '2021-06-10', 1),
(4, 'Alice', 'Williams', 'IT', 75000, '2019-08-05', NULL),
(5, 'Charlie', 'Brown', 'IT', 70000, '2020-11-12', 4),
(6, 'Diana', 'Davis', 'IT', 72000, '2021-02-28', 4),
(7, 'Eve', 'Miller', 'HR', 58000, '2020-05-18', NULL),
(8, 'Frank', 'Wilson', 'HR', 56000, '2021-09-22', 7);

INSERT INTO sales VALUES
(1, 1, '2023-01-05', 1500.00, 'Electronics', 'North'),
(2, 1, '2023-01-12', 2000.00, 'Electronics', 'North'),
(3, 2, '2023-01-08', 1800.00, 'Clothing', 'South'),
(4, 2, '2023-01-15', 2200.00, 'Electronics', 'South'),
(5, 3, '2023-01-10', 1600.00, 'Clothing', 'East'),
(6, 1, '2023-02-03', 2500.00, 'Electronics', 'North'),
(7, 2, '2023-02-07', 1900.00, 'Clothing', 'South'),
(8, 3, '2023-02-14', 2100.00, 'Electronics', 'East');
```

---

## ROW_NUMBER()

Assigns a unique sequential integer to rows within a partition, starting from 1.

### Syntax

```sql
ROW_NUMBER() OVER (
    [PARTITION BY partition_expression]
    ORDER BY sort_expression
)
```

### Example 1: Basic ROW_NUMBER

```sql
-- Assign row numbers to all employees
SELECT 
    employee_id,
    first_name,
    last_name,
    department,
    salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num
FROM employees;
```

**Result:**
```
employee_id | first_name | last_name | department | salary  | row_num
------------|------------|-----------|------------|---------|--------
4           | Alice      | Williams  | IT         | 75000   | 1
6           | Diana      | Davis     | IT         | 72000   | 2
5           | Charlie    | Brown     | IT         | 70000   | 3
2           | Jane       | Smith     | Sales      | 65000   | 4
1           | John       | Doe       | Sales      | 60000   | 5
7           | Eve        | Miller    | HR         | 58000   | 6
8           | Frank      | Wilson    | HR         | 56000   | 7
3           | Bob        | Johnson   | Sales      | 55000   | 8
```

### Example 2: ROW_NUMBER with PARTITION BY

```sql
-- Assign row numbers within each department
SELECT 
    employee_id,
    first_name,
    last_name,
    department,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department 
        ORDER BY salary DESC
    ) AS dept_rank
FROM employees;
```

**Result:**
```
employee_id | first_name | last_name | department | salary  | dept_rank
------------|------------|-----------|------------|---------|----------
7           | Eve        | Miller    | HR         | 58000   | 1
8           | Frank      | Wilson    | HR         | 56000   | 2
4           | Alice      | Williams  | IT         | 75000   | 1
6           | Diana      | Davis     | IT         | 72000   | 2
5           | Charlie    | Brown     | IT         | 70000   | 3
2           | Jane       | Smith     | Sales      | 65000   | 1
1           | John       | Doe       | Sales      | 60000   | 2
3           | Bob        | Johnson   | Sales      | 55000   | 3
```

### Example 3: Pagination with ROW_NUMBER

```sql
-- Get page 2 of results (rows 6-10)
WITH numbered_employees AS (
    SELECT 
        employee_id,
        first_name,
        last_name,
        salary,
        ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num
    FROM employees
)
SELECT *
FROM numbered_employees
WHERE row_num BETWEEN 6 AND 10;
```

### Example 4: Remove Duplicates with ROW_NUMBER

```sql
-- Remove duplicate sales records (keep first occurrence)
WITH ranked_sales AS (
    SELECT 
        *,
        ROW_NUMBER() OVER (
            PARTITION BY employee_id, sale_date, amount 
            ORDER BY sale_id
        ) AS rn
    FROM sales
)
DELETE FROM sales
WHERE sale_id IN (
    SELECT sale_id 
    FROM ranked_sales 
    WHERE rn > 1
);
```

---

## RANK() and DENSE_RANK()

Both functions assign ranks to rows, but handle ties differently.

### Differences

```
┌──────────────────────────────────────────────────────────┐
│         RANK() vs DENSE_RANK() vs ROW_NUMBER()           │
├──────────┬──────────┬──────────────┬─────────────────────┤
│  Salary  │  RANK()  │ DENSE_RANK() │   ROW_NUMBER()      │
├──────────┼──────────┼──────────────┼─────────────────────┤
│  75000   │    1     │      1       │         1           │
│  72000   │    2     │      2       │         2           │
│  70000   │    3     │      3       │         3           │
│  65000   │    4     │      4       │         4           │
│  60000   │    5     │      5       │         5           │
│  60000   │    5     │      5       │         6  ← Unique │
│  58000   │    7     │      6       │         7           │
│          │    ↑     │      ↑       │                     │
│          │  Skips   │   No Skip    │                     │
└──────────┴──────────┴──────────────┴─────────────────────┘
```

### Example 1: RANK() Function

```sql
-- Rank employees by salary (with gaps for ties)
SELECT 
    employee_id,
    first_name,
    last_name,
    department,
    salary,
    RANK() OVER (ORDER BY salary DESC) AS salary_rank
FROM employees;
```

### Example 2: DENSE_RANK() Function

```sql
-- Dense rank employees by salary (no gaps for ties)
SELECT 
    employee_id,
    first_name,
    last_name,
    department,
    salary,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_dense_rank
FROM employees;
```

### Example 3: Comparison of All Three

```sql
-- Compare ROW_NUMBER, RANK, and DENSE_RANK
SELECT 
    employee_id,
    first_name,
    department,
    salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
    RANK() OVER (ORDER BY salary DESC) AS rank,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rank
FROM employees;
```

### Example 4: Top N per Group

```sql
-- Get top 2 highest paid employees per department
WITH ranked_employees AS (
    SELECT 
        employee_id,
        first_name,
        last_name,
        department,
        salary,
        RANK() OVER (
            PARTITION BY department 
            ORDER BY salary DESC
        ) AS dept_rank
    FROM employees
)
SELECT *
FROM ranked_employees
WHERE dept_rank <= 2;
```

### Example 5: Rank with Multiple Criteria

```sql
-- Rank employees by salary, then by hire date
SELECT 
    employee_id,
    first_name,
    last_name,
    salary,
    hire_date,
    RANK() OVER (
        ORDER BY salary DESC, hire_date ASC
    ) AS combined_rank
FROM employees;
```

---

## NTILE()

Divides rows into a specified number of approximately equal groups.

### Syntax

```sql
NTILE(number_of_buckets) OVER (
    [PARTITION BY partition_expression]
    ORDER BY sort_expression
)
```

### Example 1: Quartiles

```sql
-- Divide employees into 4 salary quartiles
SELECT 
    employee_id,
    first_name,
    last_name,
    salary,
    NTILE(4) OVER (ORDER BY salary) AS salary_quartile
FROM employees;
```

**Result:**
```
employee_id | first_name | last_name | salary  | salary_quartile
------------|------------|-----------|---------|----------------
3           | Bob        | Johnson   | 55000   | 1
8           | Frank      | Wilson    | 56000   | 1
7           | Eve        | Miller    | 58000   | 2
1           | John       | Doe       | 60000   | 2
2           | Jane       | Smith     | 65000   | 3
5           | Charlie    | Brown     | 70000   | 3
6           | Diana      | Davis     | 72000   | 4
4           | Alice      | Williams  | 75000   | 4
```

### Example 2: Percentiles

```sql
-- Divide into 100 percentiles
SELECT 
    employee_id,
    first_name,
    salary,
    NTILE(100) OVER (ORDER BY salary) AS percentile
FROM employees;
```

### Example 3: NTILE by Department

```sql
-- Divide each department into 2 groups
SELECT 
    employee_id,
    first_name,
    department,
    salary,
    NTILE(2) OVER (
        PARTITION BY department 
        ORDER BY salary
    ) AS dept_half
FROM employees;
```

### Example 4: Performance Categories

```sql
-- Categorize sales performance
SELECT 
    employee_id,
    SUM(amount) AS total_sales,
    NTILE(3) OVER (ORDER BY SUM(amount)) AS performance_tier,
    CASE NTILE(3) OVER (ORDER BY SUM(amount))
        WHEN 1 THEN 'Low Performer'
        WHEN 2 THEN 'Average Performer'
        WHEN 3 THEN 'Top Performer'
    END AS performance_category
FROM sales
GROUP BY employee_id;
```

---

## LAG() and LEAD()

Access data from previous (LAG) or next (LEAD) rows without self-joins.

### Syntax

```sql
LAG(expression [, offset [, default]]) OVER (
    [PARTITION BY partition_expression]
    ORDER BY sort_expression
)

LEAD(expression [, offset [, default]]) OVER (
    [PARTITION BY partition_expression]
    ORDER BY sort_expression
)
```

### Example 1: Previous and Next Values

```sql
-- Compare each employee's salary with previous and next
SELECT 
    employee_id,
    first_name,
    salary,
    LAG(salary) OVER (ORDER BY salary) AS previous_salary,
    LEAD(salary) OVER (ORDER BY salary) AS next_salary
FROM employees;
```

**Result:**
```
employee_id | first_name | salary  | previous_salary | next_salary
------------|------------|---------|-----------------|------------
3           | Bob        | 55000   | NULL            | 56000
8           | Frank      | 56000   | 55000           | 58000
7           | Eve        | 58000   | 56000           | 60000
1           | John       | 60000   | 58000           | 65000
2           | Jane       | 65000   | 60000           | 70000
5           | Charlie    | 70000   | 65000           | 72000
6           | Diana      | 72000   | 70000           | 75000
4           | Alice      | 75000   | 72000           | NULL
```

### Example 2: Calculate Differences

```sql
-- Calculate salary difference from previous employee
SELECT 
    employee_id,
    first_name,
    salary,
    LAG(salary) OVER (ORDER BY salary) AS previous_salary,
    salary - LAG(salary) OVER (ORDER BY salary) AS salary_increase
FROM employees;
```

### Example 3: Month-over-Month Comparison

```sql
-- Compare sales month-over-month
SELECT 
    DATE_FORMAT(sale_date, '%Y-%m') AS month,
    SUM(amount) AS monthly_sales,
    LAG(SUM(amount)) OVER (
        ORDER BY DATE_FORMAT(sale_date, '%Y-%m')
    ) AS previous_month_sales,
    SUM(amount) - LAG(SUM(amount)) OVER (
        ORDER BY DATE_FORMAT(sale_date, '%Y-%m')
    ) AS sales_change,
    ROUND(
        (SUM(amount) - LAG(SUM(amount)) OVER (
            ORDER BY DATE_FORMAT(sale_date, '%Y-%m')
        )) / LAG(SUM(amount)) OVER (
            ORDER BY DATE_FORMAT(sale_date, '%Y-%m')
        ) * 100, 
        2
    ) AS percent_change
FROM sales
GROUP BY DATE_FORMAT(sale_date, '%Y-%m');
```

### Example 4: LAG with Offset

```sql
-- Compare with 2 rows back
SELECT 
    employee_id,
    first_name,
    hire_date,
    LAG(hire_date, 1) OVER (ORDER BY hire_date) AS prev_hire,
    LAG(hire_date, 2) OVER (ORDER BY hire_date) AS two_hires_ago
FROM employees;
```

### Example 5: LAG with Default Value

```sql
-- Use default value for first row
SELECT 
    employee_id,
    first_name,
    salary,
    LAG(salary, 1, 0) OVER (ORDER BY salary) AS previous_salary
FROM employees;
```

### Example 6: LEAD for Future Values

```sql
-- Look ahead to next 2 sales
SELECT 
    sale_id,
    sale_date,
    amount,
    LEAD(amount, 1) OVER (ORDER BY sale_date) AS next_sale,
    LEAD(amount, 2) OVER (ORDER BY sale_date) AS sale_after_next
FROM sales;
```

---

## FIRST_VALUE() and LAST_VALUE()

Return the first or last value in an ordered set of values.

### Syntax

```sql
FIRST_VALUE(expression) OVER (
    [PARTITION BY partition_expression]
    ORDER BY sort_expression
    [frame_specification]
)

LAST_VALUE(expression) OVER (
    [PARTITION BY partition_expression]
    ORDER BY sort_expression
    [frame_specification]
)
```

### Example 1: First and Last Values

```sql
-- Get highest and lowest salary in each department
SELECT 
    employee_id,
    first_name,
    department,
    salary,
    FIRST_VALUE(salary) OVER (
        PARTITION BY department 
        ORDER BY salary DESC
    ) AS highest_dept_salary,
    LAST_VALUE(salary) OVER (
        PARTITION BY department 
        ORDER BY salary DESC
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS lowest_dept_salary
FROM employees;
```

### Example 2: Compare with Best Performer

```sql
-- Compare each employee's salary with department's highest
SELECT 
    employee_id,
    first_name,
    department,
    salary,
    FIRST_VALUE(salary) OVER (
        PARTITION BY department 
        ORDER BY salary DESC
    ) AS dept_max_salary,
    salary - FIRST_VALUE(salary) OVER (
        PARTITION BY department 
        ORDER BY salary DESC
    ) AS difference_from_max
FROM employees;
```

### Example 3: First and Last Sale Dates

```sql
-- Get first and last sale date for each employee
SELECT DISTINCT
    employee_id,
    FIRST_VALUE(sale_date) OVER (
        PARTITION BY employee_id 
        ORDER BY sale_date
    ) AS first_sale_date,
    LAST_VALUE(sale_date) OVER (
        PARTITION BY employee_id 
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS last_sale_date
FROM sales;
```

### Example 4: Baseline Comparison

```sql
-- Compare all sales to first sale amount
SELECT 
    sale_id,
    employee_id,
    sale_date,
    amount,
    FIRST_VALUE(amount) OVER (
        PARTITION BY employee_id 
        ORDER BY sale_date
    ) AS baseline_amount,
    amount - FIRST_VALUE(amount) OVER (
        PARTITION BY employee_id 
        ORDER BY sale_date
    ) AS improvement
FROM sales;
```

---

## Aggregate Window Functions

Standard aggregate functions (SUM, AVG, COUNT, MIN, MAX) can be used as window functions.

### Example 1: Running Total

```sql
-- Calculate running total of sales
SELECT 
    sale_id,
    sale_date,
    amount,
    SUM(amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM sales;
```

### Example 2: Moving Average

```sql
-- Calculate 3-day moving average
SELECT 
    sale_date,
    amount,
    AVG(amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_avg_3day
FROM sales;
```

### Example 3: Cumulative Count

```sql
-- Count cumulative employees hired
SELECT 
    employee_id,
    first_name,
    hire_date,
    COUNT(*) OVER (
        ORDER BY hire_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS cumulative_hires
FROM employees;
```

### Example 4: Running Min and Max

```sql
-- Track running minimum and maximum salary
SELECT 
    employee_id,
    first_name,
    hire_date,
    salary,
    MIN(salary) OVER (
        ORDER BY hire_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS min_salary_so_far,
    MAX(salary) OVER (
        ORDER BY hire_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS max_salary_so_far
FROM employees;
```

### Example 5: Percentage of Total

```sql
-- Calculate each sale as percentage of total
SELECT 
    sale_id,
    employee_id,
    amount,
    SUM(amount) OVER () AS total_sales,
    ROUND(amount / SUM(amount) OVER () * 100, 2) AS percent_of_total
FROM sales;
```

### Example 6: Department Aggregates

```sql
-- Show individual and department totals
SELECT 
    employee_id,
    first_name,
    department,
    salary,
    SUM(salary) OVER (PARTITION BY department) AS dept_total_salary,
    AVG(salary) OVER (PARTITION BY department) AS dept_avg_salary,
    COUNT(*) OVER (PARTITION BY department) AS dept_employee_count
FROM employees;
```

---

## PARTITION BY Clause

Divides the result set into partitions to which the window function is applied.

### Example 1: Rank Within Partitions

```sql
-- Rank employees within each department
SELECT 
    employee_id,
    first_name,
    department,
    salary,
    RANK() OVER (
        PARTITION BY department 
        ORDER BY salary DESC
    ) AS dept_rank
FROM employees;
```

### Example 2: Multiple Partitions

```sql
-- Partition by department and calculate statistics
SELECT 
    employee_id,
    first_name,
    department,
    salary,
    AVG(salary) OVER (PARTITION BY department) AS dept_avg,
    salary - AVG(salary) OVER (PARTITION BY department) AS diff_from_avg,
    RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
FROM employees;
```

### Example 3: Running Total by Partition

```sql
-- Running total of sales by employee
SELECT 
    sale_id,
    employee_id,
    sale_date,
    amount,
    SUM(amount) OVER (
        PARTITION BY employee_id 
        ORDER BY sale_date
    ) AS employee_running_total
FROM sales;
```

---

## ORDER BY in Window Functions

Defines the logical order of rows within each partition.

### Example 1: Different Orderings

```sql
-- Compare different ordering
SELECT 
    employee_id,
    first_name,
    salary,
    hire_date,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS by_salary,
    ROW_NUMBER() OVER (ORDER BY hire_date) AS by_hire_date,
    ROW_NUMBER() OVER (ORDER BY first_name) AS by_name
FROM employees;
```

### Example 2: Multiple Sort Columns

```sql
-- Order by multiple columns
SELECT 
    employee_id,
    first_name,
    department,
    salary,
    RANK() OVER (
        ORDER BY department, salary DESC
    ) AS combined_rank
FROM employees;
```

---

## Frame Specifications

Define which rows are included in the window frame relative to the current row.

### Frame Types

```
┌──────────────────────────────────────────────────────────┐
│                  FRAME SPECIFICATIONS                     │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  ROWS BETWEEN:                                            │
│    - UNBOUNDED PRECEDING  ← Start of partition           │
│    - n PRECEDING          ← n rows before current        │
│    - CURRENT ROW          ← Current row                  │
│    - n FOLLOWING          ← n rows after current         │
│    - UNBOUNDED FOLLOWING  ← End of partition             │
│                                                           │
│  RANGE BETWEEN:                                           │
│    - Same options as ROWS                                │
│    - Based on value range, not row count                 │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Example 1: ROWS Frame

```sql
-- Moving average with ROWS frame
SELECT 
    sale_date,
    amount,
    AVG(amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
    ) AS moving_avg_3rows
FROM sales;
```

### Example 2: RANGE Frame

```sql
-- Sum of sales within same day
SELECT 
    sale_id,
    sale_date,
    amount,
    SUM(amount) OVER (
        ORDER BY sale_date
        RANGE BETWEEN CURRENT ROW AND CURRENT ROW
    ) AS same_day_total
FROM sales;
```

### Example 3: Unbounded Frame

```sql
-- Running total from start to current row
SELECT 
    sale_id,
    sale_date,
    amount,
    SUM(amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM sales;
```

### Example 4: Custom Frame

```sql
-- 7-day moving average
SELECT 
    sale_date,
    amount,
    AVG(amount) OVER (
        ORDER BY sale_date
        RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW
    ) AS avg_7day
FROM sales;
```

---

## Advanced Window Functions

### Example 1: Conditional Window Functions

```sql
-- Count high-value sales per employee
SELECT 
    employee_id,
    sale_date,
    amount,
    COUNT(CASE WHEN amount > 2000 THEN 1 END) OVER (
        PARTITION BY employee_id
        ORDER BY sale_date
    ) AS high_value_sales_count
FROM sales;
```

### Example 2: Multiple Window Specifications

```sql
-- Use multiple window specifications
SELECT 
    employee_id,
    first_name,
    department,
    salary,
    AVG(salary) OVER w1 AS dept_avg,
    RANK() OVER w2 AS dept_rank,
    ROW_NUMBER() OVER w3 AS overall_row
FROM employees
WINDOW 
    w1 AS (PARTITION BY department),
    w2 AS (PARTITION BY department ORDER BY salary DESC),
    w3 AS (ORDER BY salary DESC);
```

### Example 3: Nested Window Functions

```sql
-- Rank of department averages
WITH dept_avg AS (
    SELECT 
        department,
        AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
)
SELECT 
    department,
    avg_salary,
    RANK() OVER (ORDER BY avg_salary DESC) AS dept_rank
FROM dept_avg;
```

### Example 4: Gap and Island Problem

```sql
-- Find consecutive sales sequences
WITH sales_with_gaps AS (
    SELECT 
        sale_id,
        sale_date,
        sale_date - INTERVAL ROW_NUMBER() OVER (ORDER BY sale_date) DAY AS grp
    FROM sales
)
SELECT 
    MIN(sale_date) AS sequence_start,
    MAX(sale_date) AS sequence_end,
    COUNT(*) AS consecutive_days
FROM sales_with_gaps
GROUP BY grp;
```

---

## Best Practices

### 1. Use Appropriate Window Function

```sql
-- ✅ Good: Use ROW_NUMBER for unique ranking
SELECT 
    employee_id,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS unique_rank
FROM employees;

-- ❌ Bad: Using RANK when you need unique values
SELECT 
    employee_id,
    RANK() OVER (ORDER BY salary DESC) AS rank  -- Can have duplicates
FROM employees;
```

### 2. Specify Frame Explicitly

```sql
-- ✅ Good: Explicit frame specification
SELECT 
    sale_date,
    amount,
    SUM(amount) OVER (
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM sales;

-- ⚠️ Implicit: Default frame may not be what you expect
SELECT 
    sale_date,
    amount,
    SUM(amount) OVER (ORDER BY sale_date) AS running_total
FROM sales;
```

### 3. Use PARTITION BY for Group Operations

```sql
-- ✅ Good: Partition by department
SELECT 
    employee_id,
    department,
    salary,
    AVG(salary) OVER (PARTITION BY department) AS dept_avg
FROM employees;

-- ❌ Bad: Separate query for each department
SELECT 
    employee_id,
    department,
    salary,
    (SELECT AVG(salary) FROM employees e2 WHERE e2.department = e1.department) AS dept_avg
FROM employees e1;
```

### 4. Index Columns Used in ORDER BY

```sql
-- Create indexes for better performance
CREATE INDEX idx_sales_date ON sales(sale_date);
CREATE INDEX idx_employee_salary ON employees(department, salary);
```

### 5. Use CTEs for Readability

```sql
-- ✅ Good: Use CTE for complex window functions
WITH ranked_employees AS (
    SELECT 
        employee_id,
        first_name,
        department,
        salary,
        RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
    FROM employees
)
SELECT *
FROM ranked_employees
WHERE dept_rank <= 3;
```

### 6. Be Careful with LAST_VALUE

```sql
-- ✅ Good: Specify full frame for LAST_VALUE
SELECT 
    employee_id,
    salary,
    LAST_VALUE(salary) OVER (
        ORDER BY salary
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS max_salary
FROM employees;

-- ❌ Bad: Default frame may not include all rows
SELECT 
    employee_id,
    salary,
    LAST_VALUE(salary) OVER (ORDER BY salary) AS max_salary
FROM employees;
```

### 7. Consider Performance

```sql
-- ✅ Good: Single window function pass
SELECT 
    employee_id,
    salary,
    AVG(salary) OVER (PARTITION BY department) AS dept_avg,
    MAX(salary) OVER (PARTITION BY department) AS dept_max
FROM employees;

-- ❌ Bad: Multiple subqueries
SELECT 
    employee_id,
    salary,
    (SELECT AVG(salary) FROM employees e2 WHERE e2.department = e1.department) AS dept_avg,
    (SELECT MAX(salary) FROM employees e2 WHERE e2.department = e1.department) AS dept_max
FROM employees e1;
```

### 8. Document Complex Window Functions

```sql
-- ✅ Good: Well-documented complex query
SELECT 
    employee_id,
    sale_date,
    amount,
    -- Calculate 7-day moving average of sales
    AVG(amount) OVER (
        PARTITION BY employee_id
        ORDER BY sale_date
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) AS moving_avg_7day,
    -- Calculate percentage change from previous sale
    ROUND(
        (amount - LAG(amount) OVER (
            PARTITION BY employee_id 
            ORDER BY sale_date
        )) / LAG(amount) OVER (
            PARTITION BY employee_id 
            ORDER BY sale_date
        ) * 100,
        2
    ) AS pct_change
FROM sales;
```

---

## Summary

This section covered:
- ✅ ROW_NUMBER() for unique sequential numbering
- ✅ RANK() and DENSE_RANK() for ranking with ties
- ✅ NTILE() for dividing into buckets
- ✅ LAG() and LEAD() for accessing adjacent rows
- ✅ FIRST_VALUE() and LAST_VALUE() for boundary values
- ✅ Aggregate window functions (SUM, AVG, COUNT, MIN, MAX)
- ✅ PARTITION BY for grouping
- ✅ ORDER BY for sorting within windows
- ✅ Frame specifications (ROWS and RANGE)
- ✅ Advanced techniques and best practices

**Next:** [Views](../08-views/README.md)

---

[← Back to Main](../README.md) | [Next: Views →](../08-views/README.md)