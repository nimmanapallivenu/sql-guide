# SQL Constraints

## Table of Contents
1. [Introduction to Constraints](#introduction-to-constraints)
2. [PRIMARY KEY Constraint](#primary-key-constraint)
3. [FOREIGN KEY Constraint](#foreign-key-constraint)
4. [UNIQUE Constraint](#unique-constraint)
5. [NOT NULL Constraint](#not-null-constraint)
6. [CHECK Constraint](#check-constraint)
7. [DEFAULT Constraint](#default-constraint)
8. [Constraint Management](#constraint-management)
9. [Best Practices](#best-practices)

---

## Introduction to Constraints

**Constraints** are rules enforced on data columns to maintain data integrity and accuracy in the database.

```
┌─────────────────────────────────────────────────────────────┐
│                    SQL CONSTRAINTS                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  PRIMARY KEY  →  Uniquely identifies each record            │
│  FOREIGN KEY  →  Links tables and enforces referential      │
│                  integrity                                   │
│  UNIQUE       →  Ensures all values are different           │
│  NOT NULL     →  Ensures column cannot have NULL value      │
│  CHECK        →  Ensures values meet specific condition     │
│  DEFAULT      →  Sets default value when none provided      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Types of Constraints

| Constraint | Purpose | Allows NULL | Multiple per Table |
|------------|---------|-------------|-------------------|
| PRIMARY KEY | Unique identifier | No | One |
| FOREIGN KEY | Referential integrity | Yes | Multiple |
| UNIQUE | Unique values | Yes (one NULL) | Multiple |
| NOT NULL | Mandatory values | No | Multiple |
| CHECK | Value validation | Yes | Multiple |
| DEFAULT | Default values | N/A | Multiple |

---

## PRIMARY KEY Constraint

A **PRIMARY KEY** uniquely identifies each record in a table. It must contain unique values and cannot contain NULL values.

### Characteristics
- ✅ Unique values only
- ✅ Cannot be NULL
- ✅ Only one per table
- ✅ Automatically creates an index
- ✅ Can be single column or composite

### Example 1: Single Column Primary Key

```sql
-- Method 1: Inline definition
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL
);

-- Method 2: Table-level definition
CREATE TABLE customers (
    customer_id INT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    PRIMARY KEY (customer_id)
);

-- Method 3: Named constraint
CREATE TABLE customers (
    customer_id INT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    CONSTRAINT pk_customers PRIMARY KEY (customer_id)
);
```

### Example 2: Auto-Increment Primary Key

```sql
-- MySQL
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL
);

-- SQL Server
CREATE TABLE customers (
    customer_id INT PRIMARY KEY IDENTITY(1,1),
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL
);

-- PostgreSQL
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL
);

-- Oracle
CREATE TABLE customers (
    customer_id NUMBER PRIMARY KEY,
    first_name VARCHAR2(50) NOT NULL,
    last_name VARCHAR2(50) NOT NULL,
    email VARCHAR2(100) NOT NULL
);

CREATE SEQUENCE customer_seq START WITH 1 INCREMENT BY 1;

-- Use in INSERT
INSERT INTO customers (customer_id, first_name, last_name, email)
VALUES (customer_seq.NEXTVAL, 'John', 'Doe', 'john@example.com');
```

### Example 3: Composite Primary Key

```sql
-- Primary key on multiple columns
CREATE TABLE order_details (
    order_id INT,
    product_id INT,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    PRIMARY KEY (order_id, product_id)
);

-- Named composite primary key
CREATE TABLE enrollment (
    student_id INT,
    course_id INT,
    enrollment_date DATE NOT NULL,
    grade VARCHAR(2),
    CONSTRAINT pk_enrollment PRIMARY KEY (student_id, course_id)
);

-- Real-world example: Flight booking
CREATE TABLE flight_seats (
    flight_id INT,
    seat_number VARCHAR(5),
    passenger_name VARCHAR(100),
    booking_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT pk_flight_seats PRIMARY KEY (flight_id, seat_number)
);
```

### Example 4: Adding Primary Key to Existing Table

```sql
-- Add primary key
ALTER TABLE customers
ADD PRIMARY KEY (customer_id);

-- Add named primary key
ALTER TABLE customers
ADD CONSTRAINT pk_customers PRIMARY KEY (customer_id);

-- Add composite primary key
ALTER TABLE order_details
ADD CONSTRAINT pk_order_details PRIMARY KEY (order_id, product_id);
```

### Example 5: Dropping Primary Key

```sql
-- MySQL
ALTER TABLE customers
DROP PRIMARY KEY;

-- SQL Server
ALTER TABLE customers
DROP CONSTRAINT pk_customers;

-- PostgreSQL
ALTER TABLE customers
DROP CONSTRAINT pk_customers;

-- Oracle
ALTER TABLE customers
DROP PRIMARY KEY;
```

---

## FOREIGN KEY Constraint

A **FOREIGN KEY** is a field (or collection of fields) that refers to the PRIMARY KEY in another table. It enforces referential integrity.

### Characteristics
- ✅ Links two tables together
- ✅ Prevents invalid data
- ✅ Can be NULL (unless NOT NULL specified)
- ✅ Multiple foreign keys per table allowed
- ✅ References must exist in parent table

### Referential Actions

```
┌─────────────────────────────────────────────────────────────┐
│              FOREIGN KEY ACTIONS                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  CASCADE      →  Automatically update/delete child records  │
│  SET NULL     →  Set foreign key to NULL                    │
│  SET DEFAULT  →  Set foreign key to default value           │
│  RESTRICT     →  Prevent parent deletion if children exist  │
│  NO ACTION    →  Same as RESTRICT (default)                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Example 1: Basic Foreign Key

```sql
-- Parent table
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE
);

-- Child table with foreign key
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- Named foreign key
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(10,2) NOT NULL,
    CONSTRAINT fk_orders_customers 
        FOREIGN KEY (customer_id) 
        REFERENCES customers(customer_id)
);
```

### Example 2: Foreign Key with CASCADE

```sql
-- ON DELETE CASCADE: Delete child records when parent is deleted
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(10,2) NOT NULL,
    CONSTRAINT fk_orders_customers 
        FOREIGN KEY (customer_id) 
        REFERENCES customers(customer_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);

-- Example behavior:
-- If customer_id 1 is deleted from customers table,
-- all orders with customer_id 1 are automatically deleted

-- If customer_id 1 is updated to 100 in customers table,
-- all orders with customer_id 1 are automatically updated to 100
```

### Example 3: Foreign Key with SET NULL

```sql
-- ON DELETE SET NULL: Set foreign key to NULL when parent is deleted
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,  -- Note: NOT NULL removed to allow NULL
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(10,2) NOT NULL,
    CONSTRAINT fk_orders_customers 
        FOREIGN KEY (customer_id) 
        REFERENCES customers(customer_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);

-- Example behavior:
-- If customer_id 1 is deleted from customers table,
-- customer_id in orders is set to NULL (order record remains)
```

### Example 4: Foreign Key with RESTRICT

```sql
-- ON DELETE RESTRICT: Prevent deletion if child records exist
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(10,2) NOT NULL,
    CONSTRAINT fk_orders_customers 
        FOREIGN KEY (customer_id) 
        REFERENCES customers(customer_id)
        ON DELETE RESTRICT
        ON UPDATE RESTRICT
);

-- Example behavior:
-- Cannot delete customer_id 1 from customers table
-- if any orders exist with customer_id 1
-- Error: Cannot delete or update a parent row
```

### Example 5: Multiple Foreign Keys

```sql
-- Table with multiple foreign keys
CREATE TABLE order_details (
    order_detail_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    CONSTRAINT fk_orderdetails_orders 
        FOREIGN KEY (order_id) 
        REFERENCES orders(order_id)
        ON DELETE CASCADE,
    CONSTRAINT fk_orderdetails_products 
        FOREIGN KEY (product_id) 
        REFERENCES products(product_id)
        ON DELETE RESTRICT
);
```

### Example 6: Self-Referencing Foreign Key

```sql
-- Employee table with manager reference
CREATE TABLE employees (
    employee_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    manager_id INT,
    CONSTRAINT fk_employees_manager 
        FOREIGN KEY (manager_id) 
        REFERENCES employees(employee_id)
        ON DELETE SET NULL
);

-- Example data:
INSERT INTO employees (employee_id, first_name, last_name, manager_id)
VALUES 
    (1, 'John', 'CEO', NULL),           -- CEO has no manager
    (2, 'Jane', 'Manager', 1),          -- Reports to CEO
    (3, 'Bob', 'Employee', 2),          -- Reports to Jane
    (4, 'Alice', 'Employee', 2);        -- Reports to Jane
```

### Example 7: Composite Foreign Key

```sql
-- Parent table with composite primary key
CREATE TABLE courses (
    department_code VARCHAR(10),
    course_number VARCHAR(10),
    course_name VARCHAR(100) NOT NULL,
    credits INT NOT NULL,
    PRIMARY KEY (department_code, course_number)
);

-- Child table with composite foreign key
CREATE TABLE course_sections (
    section_id INT PRIMARY KEY AUTO_INCREMENT,
    department_code VARCHAR(10),
    course_number VARCHAR(10),
    semester VARCHAR(20) NOT NULL,
    instructor VARCHAR(100),
    CONSTRAINT fk_sections_courses 
        FOREIGN KEY (department_code, course_number) 
        REFERENCES courses(department_code, course_number)
        ON DELETE CASCADE
);
```

### Example 8: Adding Foreign Key to Existing Table

```sql
-- Add foreign key
ALTER TABLE orders
ADD FOREIGN KEY (customer_id) REFERENCES customers(customer_id);

-- Add named foreign key with actions
ALTER TABLE orders
ADD CONSTRAINT fk_orders_customers 
    FOREIGN KEY (customer_id) 
    REFERENCES customers(customer_id)
    ON DELETE CASCADE
    ON UPDATE CASCADE;

-- Add composite foreign key
ALTER TABLE course_sections
ADD CONSTRAINT fk_sections_courses 
    FOREIGN KEY (department_code, course_number) 
    REFERENCES courses(department_code, course_number);
```

### Example 9: Dropping Foreign Key

```sql
-- MySQL
ALTER TABLE orders
DROP FOREIGN KEY fk_orders_customers;

-- SQL Server
ALTER TABLE orders
DROP CONSTRAINT fk_orders_customers;

-- PostgreSQL
ALTER TABLE orders
DROP CONSTRAINT fk_orders_customers;

-- Oracle
ALTER TABLE orders
DROP CONSTRAINT fk_orders_customers;
```

---

## UNIQUE Constraint

A **UNIQUE** constraint ensures that all values in a column are different. Unlike PRIMARY KEY, a table can have multiple UNIQUE constraints, and UNIQUE columns can contain NULL values.

### Characteristics
- ✅ All values must be unique
- ✅ Can contain NULL (one NULL in most databases)
- ✅ Multiple UNIQUE constraints per table
- ✅ Automatically creates an index
- ✅ Can be single or composite

### Example 1: Single Column UNIQUE

```sql
-- Method 1: Inline definition
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(20) UNIQUE,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL
);

-- Method 2: Table-level definition
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(100),
    phone VARCHAR(20),
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    UNIQUE (email),
    UNIQUE (phone)
);

-- Method 3: Named constraint
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(100),
    phone VARCHAR(20),
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    CONSTRAINT uq_customers_email UNIQUE (email),
    CONSTRAINT uq_customers_phone UNIQUE (phone)
);
```

### Example 2: Composite UNIQUE Constraint

```sql
-- Unique combination of columns
CREATE TABLE course_enrollment (
    enrollment_id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    semester VARCHAR(20) NOT NULL,
    enrollment_date DATE NOT NULL,
    CONSTRAINT uq_enrollment UNIQUE (student_id, course_id, semester)
);

-- Real-world example: Product SKU
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    sku VARCHAR(50) NOT NULL,
    name VARCHAR(100) NOT NULL,
    category VARCHAR(50),
    price DECIMAL(10,2) NOT NULL,
    CONSTRAINT uq_products_sku UNIQUE (sku)
);

-- Unique combination: No duplicate bookings
CREATE TABLE room_bookings (
    booking_id INT PRIMARY KEY AUTO_INCREMENT,
    room_id INT NOT NULL,
    booking_date DATE NOT NULL,
    time_slot VARCHAR(20) NOT NULL,
    customer_id INT NOT NULL,
    CONSTRAINT uq_room_booking UNIQUE (room_id, booking_date, time_slot)
);
```

### Example 3: Adding UNIQUE to Existing Table

```sql
-- Add unique constraint
ALTER TABLE customers
ADD UNIQUE (email);

-- Add named unique constraint
ALTER TABLE customers
ADD CONSTRAINT uq_customers_email UNIQUE (email);

-- Add composite unique constraint
ALTER TABLE course_enrollment
ADD CONSTRAINT uq_enrollment UNIQUE (student_id, course_id, semester);
```

### Example 4: Dropping UNIQUE Constraint

```sql
-- MySQL
ALTER TABLE customers
DROP INDEX uq_customers_email;

-- SQL Server
ALTER TABLE customers
DROP CONSTRAINT uq_customers_email;

-- PostgreSQL
ALTER TABLE customers
DROP CONSTRAINT uq_customers_email;

-- Oracle
ALTER TABLE customers
DROP CONSTRAINT uq_customers_email;
```

### Example 5: UNIQUE vs PRIMARY KEY

```sql
CREATE TABLE users (
    -- PRIMARY KEY: One per table, cannot be NULL
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    
    -- UNIQUE: Multiple allowed, can be NULL
    email VARCHAR(100) UNIQUE NOT NULL,
    username VARCHAR(50) UNIQUE NOT NULL,
    phone VARCHAR(20) UNIQUE,  -- Can be NULL
    
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL
);

-- Valid inserts:
INSERT INTO users (email, username, phone, first_name, last_name)
VALUES ('john@example.com', 'john123', '555-0100', 'John', 'Doe');

INSERT INTO users (email, username, phone, first_name, last_name)
VALUES ('jane@example.com', 'jane456', NULL, 'Jane', 'Smith');  -- NULL phone OK

-- Invalid insert (duplicate email):
INSERT INTO users (email, username, phone, first_name, last_name)
VALUES ('john@example.com', 'john789', '555-0200', 'John', 'Smith');  -- ERROR!
```

---

## NOT NULL Constraint

A **NOT NULL** constraint ensures that a column cannot have a NULL value.

### Characteristics
- ✅ Column must have a value
- ✅ Cannot insert/update with NULL
- ✅ Multiple NOT NULL constraints per table
- ✅ Does not create an index

### Example 1: Basic NOT NULL

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    phone VARCHAR(20),  -- Optional, can be NULL
    address VARCHAR(200)  -- Optional, can be NULL
);

-- Valid insert:
INSERT INTO customers (first_name, last_name, email)
VALUES ('John', 'Doe', 'john@example.com');

-- Invalid insert (missing required field):
INSERT INTO customers (first_name, email)
VALUES ('John', 'john@example.com');  -- ERROR: last_name is required
```

### Example 2: NOT NULL with DEFAULT

```sql
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL,
    quantity INT NOT NULL DEFAULT 0,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Insert without optional fields (uses defaults):
INSERT INTO products (name, price)
VALUES ('Product A', 29.99);
-- quantity = 0, is_active = TRUE, created_at = current timestamp
```

### Example 3: Adding NOT NULL to Existing Column

```sql
-- First, update existing NULL values
UPDATE customers
SET phone = 'Unknown'
WHERE phone IS NULL;

-- Then add NOT NULL constraint
-- MySQL
ALTER TABLE customers
MODIFY COLUMN phone VARCHAR(20) NOT NULL;

-- SQL Server
ALTER TABLE customers
ALTER COLUMN phone VARCHAR(20) NOT NULL;

-- PostgreSQL
ALTER TABLE customers
ALTER COLUMN phone SET NOT NULL;

-- Oracle
ALTER TABLE customers
MODIFY phone VARCHAR2(20) NOT NULL;
```

### Example 4: Removing NOT NULL Constraint

```sql
-- MySQL
ALTER TABLE customers
MODIFY COLUMN phone VARCHAR(20) NULL;

-- SQL Server
ALTER TABLE customers
ALTER COLUMN phone VARCHAR(20) NULL;

-- PostgreSQL
ALTER TABLE customers
ALTER COLUMN phone DROP NOT NULL;

-- Oracle
ALTER TABLE customers
MODIFY phone VARCHAR2(20) NULL;
```

---

## CHECK Constraint

A **CHECK** constraint ensures that all values in a column satisfy a specific condition.

### Characteristics
- ✅ Validates data before insert/update
- ✅ Can reference multiple columns
- ✅ Multiple CHECK constraints per table
- ✅ Can use complex expressions

### Example 1: Simple CHECK Constraints

```sql
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    quantity INT NOT NULL,
    discount_percent DECIMAL(5,2),
    
    -- Simple checks
    CONSTRAINT chk_price CHECK (price > 0),
    CONSTRAINT chk_quantity CHECK (quantity >= 0),
    CONSTRAINT chk_discount CHECK (discount_percent BETWEEN 0 AND 100)
);
```

### Example 2: CHECK with Multiple Conditions

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    birth_date DATE NOT NULL,
    hire_date DATE NOT NULL,
    salary DECIMAL(10,2) NOT NULL,
    
    -- Age must be at least 18
    CONSTRAINT chk_age CHECK (DATEDIFF(CURDATE(), birth_date) / 365 >= 18),
    
    -- Hire date must be after birth date
    CONSTRAINT chk_hire_date CHECK (hire_date > birth_date),
    
    -- Salary must be positive
    CONSTRAINT chk_salary CHECK (salary > 0),
    
    -- Email format validation
    CONSTRAINT chk_email CHECK (email LIKE '%@%.%')
);
```

### Example 3: CHECK with Column References

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    ship_date DATE,
    subtotal DECIMAL(10,2) NOT NULL,
    tax DECIMAL(10,2) NOT NULL,
    shipping DECIMAL(10,2) NOT NULL,
    total DECIMAL(10,2) NOT NULL,
    
    -- Ship date must be after order date
    CONSTRAINT chk_ship_date CHECK (ship_date IS NULL OR ship_date >= order_date),
    
    -- Total must equal subtotal + tax + shipping
    CONSTRAINT chk_total CHECK (total = subtotal + tax + shipping),
    
    -- All amounts must be non-negative
    CONSTRAINT chk_amounts CHECK (
        subtotal >= 0 AND 
        tax >= 0 AND 
        shipping >= 0 AND 
        total >= 0
    )
);
```

### Example 4: CHECK with ENUM-like Behavior

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    status VARCHAR(20) NOT NULL,
    priority VARCHAR(10) NOT NULL,
    
    -- Status must be one of specific values
    CONSTRAINT chk_status CHECK (
        status IN ('pending', 'processing', 'shipped', 'delivered', 'cancelled')
    ),
    
    -- Priority must be one of specific values
    CONSTRAINT chk_priority CHECK (
        priority IN ('low', 'normal', 'high', 'urgent')
    )
);
```

### Example 5: CHECK with Complex Logic

```sql
CREATE TABLE discounts (
    discount_id INT PRIMARY KEY AUTO_INCREMENT,
    code VARCHAR(20) NOT NULL UNIQUE,
    discount_type VARCHAR(20) NOT NULL,
    discount_value DECIMAL(10,2) NOT NULL,
    min_purchase DECIMAL(10,2),
    max_discount DECIMAL(10,2),
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    
    -- Discount type validation
    CONSTRAINT chk_discount_type CHECK (
        discount_type IN ('percentage', 'fixed_amount')
    ),
    
    -- Percentage discounts must be between 0 and 100
    CONSTRAINT chk_percentage CHECK (
        discount_type != 'percentage' OR 
        (discount_value > 0 AND discount_value <= 100)
    ),
    
    -- Fixed amount discounts must be positive
    CONSTRAINT chk_fixed_amount CHECK (
        discount_type != 'fixed_amount' OR 
        discount_value > 0
    ),
    
    -- End date must be after start date
    CONSTRAINT chk_dates CHECK (end_date > start_date),
    
    -- Min purchase must be positive if specified
    CONSTRAINT chk_min_purchase CHECK (
        min_purchase IS NULL OR min_purchase > 0
    )
);
```

### Example 6: Adding CHECK to Existing Table

```sql
-- Add check constraint
ALTER TABLE products
ADD CONSTRAINT chk_price CHECK (price > 0);

-- Add check with multiple conditions
ALTER TABLE employees
ADD CONSTRAINT chk_salary_range CHECK (salary BETWEEN 30000 AND 200000);

-- Add check referencing multiple columns
ALTER TABLE orders
ADD CONSTRAINT chk_dates CHECK (ship_date >= order_date);
```

### Example 7: Dropping CHECK Constraint

```sql
-- MySQL/SQL Server/PostgreSQL/Oracle
ALTER TABLE products
DROP CONSTRAINT chk_price;

-- MySQL alternative
ALTER TABLE products
DROP CHECK chk_price;
```

### Example 8: Temporarily Disabling CHECK Constraints

```sql
-- SQL Server: Disable constraint
ALTER TABLE products NOCHECK CONSTRAINT chk_price;

-- Re-enable constraint
ALTER TABLE products CHECK CONSTRAINT chk_price;

-- Disable all constraints on table
ALTER TABLE products NOCHECK CONSTRAINT ALL;

-- Re-enable all constraints
ALTER TABLE products CHECK CONSTRAINT ALL;
```

---

## DEFAULT Constraint

A **DEFAULT** constraint provides a default value for a column when no value is specified during INSERT.

### Characteristics
- ✅ Provides default value
- ✅ Applied when INSERT omits column
- ✅ Can use functions (e.g., CURRENT_TIMESTAMP)
- ✅ Multiple DEFAULT constraints per table

### Example 1: Basic DEFAULT Values

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    is_active BOOLEAN DEFAULT TRUE,
    loyalty_points INT DEFAULT 0,
    registration_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    country VARCHAR(50) DEFAULT 'USA'
);

-- Insert without specifying default columns:
INSERT INTO customers (first_name, last_name, email)
VALUES ('John', 'Doe', 'john@example.com');
-- is_active = TRUE, loyalty_points = 0, 
-- registration_date = current timestamp, country = 'USA'
```

### Example 2: DEFAULT with Expressions

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    ship_date DATETIME,
    status VARCHAR(20) DEFAULT 'pending',
    subtotal DECIMAL(10,2) NOT NULL,
    tax_rate DECIMAL(5,4) DEFAULT 0.0825,  -- 8.25%
    tax DECIMAL(10,2) DEFAULT 0,
    total DECIMAL(10,2) DEFAULT 0
);
```

### Example 3: DEFAULT with Date/Time Functions

```sql
CREATE TABLE audit_log (
    log_id INT PRIMARY KEY AUTO_INCREMENT,
    action VARCHAR(50) NOT NULL,
    user_id INT NOT NULL,
    
    -- MySQL
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    -- SQL Server
    -- created_at DATETIME DEFAULT GETDATE(),
    -- updated_at DATETIME DEFAULT GETDATE(),
    
    -- PostgreSQL
    -- created_at TIMESTAMP DEFAULT NOW(),
    -- updated_at TIMESTAMP DEFAULT NOW(),
    
    log_date DATE DEFAULT (CURDATE()),
    log_year INT DEFAULT (YEAR(CURDATE())),
    log_month INT DEFAULT (MONTH(CURDATE()))
);
```

### Example 4: Adding DEFAULT to Existing Column

```sql
-- MySQL
ALTER TABLE customers
ALTER COLUMN is_active SET DEFAULT TRUE;

-- SQL Server
ALTER TABLE customers
ADD DEFAULT TRUE FOR is_active;

-- PostgreSQL
ALTER TABLE customers
ALTER COLUMN is_active SET DEFAULT TRUE;

-- Oracle
ALTER TABLE customers
MODIFY is_active DEFAULT 1;  -- 1 for TRUE
```

### Example 5: Dropping DEFAULT Constraint

```sql
-- MySQL
ALTER TABLE customers
ALTER COLUMN is_active DROP DEFAULT;

-- SQL Server
ALTER TABLE customers
DROP CONSTRAINT DF_customers_is_active;  -- Need constraint name

-- PostgreSQL
ALTER TABLE customers
ALTER COLUMN is_active DROP DEFAULT;

-- Oracle
ALTER TABLE customers
MODIFY is_active DEFAULT NULL;
```

### Example 6: DEFAULT with Calculated Values

```sql
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    cost DECIMAL(10,2) NOT NULL,
    markup_percent DECIMAL(5,2) DEFAULT 50.00,
    -- Note: Cannot use calculated default in most databases
    -- price DECIMAL(10,2) DEFAULT (cost * (1 + markup_percent/100)),  -- Not supported
    price DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Use trigger or application logic for calculated defaults
```

---

## Constraint Management

### Viewing Constraints

```sql
-- MySQL: View all constraints
SELECT 
    CONSTRAINT_NAME,
    CONSTRAINT_TYPE,
    TABLE_NAME
FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS
WHERE TABLE_SCHEMA = 'your_database';

-- View foreign keys
SELECT 
    CONSTRAINT_NAME,
    TABLE_NAME,
    COLUMN_NAME,
    REFERENCED_TABLE_NAME,
    REFERENCED_COLUMN_NAME
FROM INFORMATION_SCHEMA.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = 'your_database'
  AND REFERENCED_TABLE_NAME IS NOT NULL;

-- SQL Server: View constraints
SELECT 
    OBJECT_NAME(object_id) AS constraint_name,
    type_desc,
    OBJECT_NAME(parent_object_id) AS table_name
FROM sys.objects
WHERE type_desc LIKE '%CONSTRAINT%';

-- PostgreSQL: View constraints
SELECT
    conname AS constraint_name,
    contype AS constraint_type,
    conrelid::regclass AS table_name
FROM pg_constraint
WHERE connamespace = 'public'::regnamespace;
```

### Naming Conventions

```sql
-- Good naming conventions:
-- pk_tablename          - Primary Key
-- fk_table1_table2      - Foreign Key
-- uq_tablename_column   - Unique
-- chk_tablename_column  - Check
-- df_tablename_column   - Default

CREATE TABLE orders (
    order_id INT,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    status VARCHAR(20) NOT NULL,
    total DECIMAL(10,2) NOT NULL,
    
    CONSTRAINT pk_orders PRIMARY KEY (order_id),
    CONSTRAINT fk_orders_customers FOREIGN KEY (customer_id) 
        REFERENCES customers(customer_id),
    CONSTRAINT chk_orders_total CHECK (total >= 0),
    CONSTRAINT chk_orders_status CHECK (status IN ('pending', 'completed', 'cancelled'))
);
```

---

## Best Practices

### 1. Always Use Primary Keys

```sql
-- ✅ GOOD: Every table has a primary key
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(100) NOT NULL UNIQUE,
    first_name VARCHAR(50) NOT NULL
);

-- ❌ BAD: No primary key
CREATE TABLE customers (
    email VARCHAR(100) NOT NULL,
    first_name VARCHAR(50) NOT NULL
);
```

### 2. Use Foreign Keys for Referential Integrity

```sql
-- ✅ GOOD: Foreign key enforces relationship
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    CONSTRAINT fk_orders_customers 
        FOREIGN KEY (customer_id) 
        REFERENCES customers(customer_id)
        ON DELETE RESTRICT
);

-- ❌ BAD: No foreign key (orphaned records possible)
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL
);
```

### 3. Use NOT NULL for Required Fields

```sql
-- ✅ GOOD: Required fields are NOT NULL
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    phone VARCHAR(20)  -- Optional
);
```

### 4. Use CHECK for Data Validation

```sql
-- ✅ GOOD: Validate data at database level
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    quantity INT NOT NULL,
    CONSTRAINT chk_price CHECK (price > 0),
    CONSTRAINT chk_quantity CHECK (quantity >= 0)
);
```

### 5. Name Your Constraints

```sql
-- ✅ GOOD: Named constraints (easier to manage)
CREATE TABLE orders (
    order_id INT,
    customer_id INT NOT NULL,
    CONSTRAINT pk_orders PRIMARY KEY (order_id),
    CONSTRAINT fk_orders_customers FOREIGN KEY (customer_id) 
        REFERENCES customers(customer_id)
);

-- ❌ BAD: Unnamed constraints (auto-generated names)
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

### 6. Choose Appropriate Referential Actions

```sql
-- ✅ GOOD: Thoughtful referential actions
CREATE TABLE order_details (
    order_detail_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    CONSTRAINT fk_orderdetails_orders 
        FOREIGN KEY (order_id) 
        REFERENCES orders(order_id)
        ON DELETE CASCADE,  -- Delete details when order is deleted
    CONSTRAINT fk_orderdetails_products 
        FOREIGN KEY (product_id) 
        REFERENCES products(product_id)
        ON DELETE RESTRICT  -- Prevent product deletion if in orders
);
```

### 7. Use UNIQUE for Natural Keys

```sql
-- ✅ GOOD: UNIQUE on natural keys
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    ssn VARCHAR(11) UNIQUE  -- Optional but unique if provided
);
```

### 8. Document Complex Constraints

```sql
-- ✅ GOOD: Well-documented constraints
CREATE TABLE discounts (
    discount_id INT PRIMARY KEY AUTO_INCREMENT,
    code VARCHAR(20) NOT NULL UNIQUE,
    discount_type VARCHAR(20) NOT NULL,
    discount_value DECIMAL(10,2) NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    
    -- Ensure discount type is valid
    CONSTRAINT chk_discount_type CHECK (
        discount_type IN ('percentage', 'fixed_amount')
    ),
    
    -- Percentage discounts must be between 0 and 100
    CONSTRAINT chk_percentage_range CHECK (
        discount_type != 'percentage' OR 
        (discount_value > 0 AND discount_value <= 100)
    ),
    
    -- End date must be after start date
    CONSTRAINT chk_date_range CHECK (end_date > start_date)
) COMMENT = 'Stores discount codes with validation rules';
```

---

## Summary

This section covered:
- ✅ PRIMARY KEY constraints (single and composite)
- ✅ FOREIGN KEY constraints with referential actions
- ✅ UNIQUE constraints
- ✅ NOT NULL constraints
- ✅ CHECK constraints with complex validation
- ✅ DEFAULT constraints
- ✅ Constraint management and best practices

**Next:** [Joins](../04-joins/README.md)

---

[← Back to DML](../02-dml/README.md) | [Main](../README.md) | [Next: Joins →](../04-joins/README.md)