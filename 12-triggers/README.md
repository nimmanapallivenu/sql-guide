# SQL Triggers

## Table of Contents
1. [Introduction to Triggers](#introduction-to-triggers)
2. [DML Triggers](#dml-triggers)
3. [AFTER Triggers](#after-triggers)
4. [BEFORE Triggers](#before-triggers)
5. [INSTEAD OF Triggers](#instead-of-triggers)
6. [DDL Triggers](#ddl-triggers)
7. [LOGON Triggers](#logon-triggers)
8. [Trigger Execution Order](#trigger-execution-order)
9. [INSERTED and DELETED Tables](#inserted-and-deleted-tables)
10. [Trigger Management](#trigger-management)
11. [Best Practices](#best-practices)

---

## Introduction to Triggers

**Triggers** are special stored procedures that automatically execute when specific events occur in the database.

### Key Characteristics

```
┌──────────────────────────────────────────────────────────┐
│                    TRIGGER OVERVIEW                       │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  ✅ Automatic Execution                                  │
│     - Fires automatically on events                      │
│     - No explicit call needed                            │
│                                                           │
│  ✅ Event-Driven                                         │
│     - INSERT, UPDATE, DELETE                             │
│     - DDL operations                                     │
│     - Database logon                                     │
│                                                           │
│  ✅ Data Integrity                                       │
│     - Enforce business rules                             │
│     - Maintain referential integrity                     │
│     - Audit changes                                      │
│                                                           │
│  ⚠️  Performance Impact                                  │
│     - Can slow down operations                           │
│     - Should be optimized                                │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Trigger Types

```
┌──────────────────────────────────────────────────────────┐
│                     TRIGGER TYPES                         │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  DML Triggers:                                            │
│    ├─ AFTER (FOR) Triggers                               │
│    │   └─ Execute after DML operation completes          │
│    ├─ BEFORE Triggers (MySQL, PostgreSQL)                │
│    │   └─ Execute before DML operation                   │
│    └─ INSTEAD OF Triggers                                │
│        └─ Replace the DML operation                      │
│                                                           │
│  DDL Triggers:                                            │
│    └─ Fire on schema changes (CREATE, ALTER, DROP)       │
│                                                           │
│  LOGON Triggers:                                          │
│    └─ Fire when user logs into database                  │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Trigger Execution Flow

```
┌──────────────────────────────────────────────────────────┐
│              TRIGGER EXECUTION FLOW                       │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  BEFORE Trigger:                                          │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│  │   Client    │───▶│   BEFORE    │───▶│   DML Op    │ │
│  │   Request   │    │   Trigger   │    │  Execution  │ │
│  └─────────────┘    └─────────────┘    └─────────────┘ │
│                                                           │
│  AFTER Trigger:                                           │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│  │   Client    │───▶│   DML Op    │───▶│    AFTER    │ │
│  │   Request   │    │  Execution  │    │   Trigger   │ │
│  └─────────────┘    └─────────────┘    └─────────────┘ │
│                                                           │
│  INSTEAD OF Trigger:                                      │
│  ┌─────────────┐    ┌─────────────┐                     │
│  │   Client    │───▶│  INSTEAD OF │                     │
│  │   Request   │    │   Trigger   │ (DML Op skipped)    │
│  └─────────────┘    └─────────────┘                     │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Sample Tables

```sql
-- Create sample tables for examples
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(10,2) NOT NULL,
    status VARCHAR(20) DEFAULT 'pending',
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    stock_quantity INT NOT NULL DEFAULT 0
);

CREATE TABLE order_items (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);

-- Audit table
CREATE TABLE audit_log (
    audit_id INT PRIMARY KEY AUTO_INCREMENT,
    table_name VARCHAR(50) NOT NULL,
    operation VARCHAR(10) NOT NULL,
    old_values TEXT,
    new_values TEXT,
    changed_by VARCHAR(50),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## DML Triggers

DML triggers fire in response to INSERT, UPDATE, or DELETE operations.

### Trigger Events

| Event | Description | When Fired |
|-------|-------------|------------|
| **INSERT** | New row added | After/Before INSERT |
| **UPDATE** | Row modified | After/Before UPDATE |
| **DELETE** | Row removed | After/Before DELETE |

---

## AFTER Triggers

AFTER triggers execute after the DML operation completes successfully.

### Example 1: Audit Trail Trigger (MySQL)

```sql
-- MySQL: Create audit trigger for customer updates
DELIMITER //
CREATE TRIGGER trg_customers_after_update
AFTER UPDATE ON customers
FOR EACH ROW
BEGIN
    INSERT INTO audit_log (
        table_name,
        operation,
        old_values,
        new_values,
        changed_by
    )
    VALUES (
        'customers',
        'UPDATE',
        CONCAT('ID:', OLD.customer_id, 
               ' Name:', OLD.first_name, ' ', OLD.last_name,
               ' Email:', OLD.email),
        CONCAT('ID:', NEW.customer_id,
               ' Name:', NEW.first_name, ' ', NEW.last_name,
               ' Email:', NEW.email),
        USER()
    );
END //
DELIMITER ;

-- Test the trigger
UPDATE customers 
SET email = 'newemail@example.com' 
WHERE customer_id = 1;

-- Check audit log
SELECT * FROM audit_log;
```

### Example 2: Update Stock After Order (SQL Server)

```sql
-- SQL Server: Decrease stock when order item is inserted
CREATE TRIGGER trg_order_items_after_insert
ON order_items
AFTER INSERT
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Update stock quantity
    UPDATE p
    SET p.stock_quantity = p.stock_quantity - i.quantity
    FROM products p
    INNER JOIN inserted i ON p.product_id = i.product_id;
    
    -- Check for negative stock
    IF EXISTS (
        SELECT 1 FROM products WHERE stock_quantity < 0
    )
    BEGIN
        RAISERROR('Insufficient stock quantity', 16, 1);
        ROLLBACK TRANSACTION;
    END
END;
```

### Example 3: Maintain Order Total (MySQL)

```sql
-- MySQL: Update order total when items change
DELIMITER //
CREATE TRIGGER trg_order_items_after_insert
AFTER INSERT ON order_items
FOR EACH ROW
BEGIN
    UPDATE orders
    SET total_amount = (
        SELECT SUM(quantity * unit_price)
        FROM order_items
        WHERE order_id = NEW.order_id
    )
    WHERE order_id = NEW.order_id;
END //
DELIMITER ;

-- Trigger for UPDATE
DELIMITER //
CREATE TRIGGER trg_order_items_after_update
AFTER UPDATE ON order_items
FOR EACH ROW
BEGIN
    UPDATE orders
    SET total_amount = (
        SELECT SUM(quantity * unit_price)
        FROM order_items
        WHERE order_id = NEW.order_id
    )
    WHERE order_id = NEW.order_id;
END //
DELIMITER ;

-- Trigger for DELETE
DELIMITER //
CREATE TRIGGER trg_order_items_after_delete
AFTER DELETE ON order_items
FOR EACH ROW
BEGIN
    UPDATE orders
    SET total_amount = COALESCE((
        SELECT SUM(quantity * unit_price)
        FROM order_items
        WHERE order_id = OLD.order_id
    ), 0)
    WHERE order_id = OLD.order_id;
END //
DELIMITER ;
```

### Example 4: Cascade Delete with Logging (SQL Server)

```sql
-- SQL Server: Log deletions before cascading
CREATE TRIGGER trg_customers_after_delete
ON customers
AFTER DELETE
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Log deleted customer
    INSERT INTO audit_log (table_name, operation, old_values, changed_by)
    SELECT 
        'customers',
        'DELETE',
        CONCAT('ID:', customer_id, 
               ' Name:', first_name, ' ', last_name,
               ' Email:', email),
        SYSTEM_USER
    FROM deleted;
    
    -- Log associated orders
    INSERT INTO audit_log (table_name, operation, old_values, changed_by)
    SELECT 
        'orders',
        'CASCADE_DELETE',
        CONCAT('OrderID:', order_id, ' CustomerID:', customer_id),
        SYSTEM_USER
    FROM orders
    WHERE customer_id IN (SELECT customer_id FROM deleted);
END;
```

### Example 5: Prevent Invalid Data (PostgreSQL)

```sql
-- PostgreSQL: Ensure order total matches items
CREATE OR REPLACE FUNCTION check_order_total()
RETURNS TRIGGER AS $$
DECLARE
    calculated_total DECIMAL(10,2);
BEGIN
    -- Calculate total from order items
    SELECT COALESCE(SUM(quantity * unit_price), 0)
    INTO calculated_total
    FROM order_items
    WHERE order_id = NEW.order_id;
    
    -- Check if totals match
    IF ABS(NEW.total_amount - calculated_total) > 0.01 THEN
        RAISE EXCEPTION 'Order total does not match items total';
    END IF;
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_orders_check_total
AFTER INSERT OR UPDATE ON orders
FOR EACH ROW
EXECUTE FUNCTION check_order_total();
```

---

## BEFORE Triggers

BEFORE triggers execute before the DML operation, allowing modification of data.

### Example 1: Auto-Generate Values (MySQL)

```sql
-- MySQL: Generate customer code before insert
DELIMITER //
CREATE TRIGGER trg_customers_before_insert
BEFORE INSERT ON customers
FOR EACH ROW
BEGIN
    DECLARE next_code INT;
    
    -- Get next customer code
    SELECT COALESCE(MAX(customer_id), 0) + 1 INTO next_code
    FROM customers;
    
    -- Set customer code
    SET NEW.customer_code = CONCAT('CUST', LPAD(next_code, 6, '0'));
    
    -- Normalize email
    SET NEW.email = LOWER(TRIM(NEW.email));
    
    -- Set timestamps
    SET NEW.created_at = NOW();
    SET NEW.updated_at = NOW();
END //
DELIMITER ;
```

### Example 2: Data Validation (MySQL)

```sql
-- MySQL: Validate data before insert/update
DELIMITER //
CREATE TRIGGER trg_products_before_insert
BEFORE INSERT ON products
FOR EACH ROW
BEGIN
    -- Validate price
    IF NEW.price < 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Price cannot be negative';
    END IF;
    
    -- Validate stock quantity
    IF NEW.stock_quantity < 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Stock quantity cannot be negative';
    END IF;
    
    -- Normalize product name
    SET NEW.product_name = TRIM(NEW.product_name);
    
    -- Set default values
    IF NEW.stock_quantity IS NULL THEN
        SET NEW.stock_quantity = 0;
    END IF;
END //
DELIMITER ;

DELIMITER //
CREATE TRIGGER trg_products_before_update
BEFORE UPDATE ON products
FOR EACH ROW
BEGIN
    -- Validate price
    IF NEW.price < 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Price cannot be negative';
    END IF;
    
    -- Validate stock quantity
    IF NEW.stock_quantity < 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Stock quantity cannot be negative';
    END IF;
    
    -- Prevent changing product_id
    IF NEW.product_id != OLD.product_id THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Cannot change product_id';
    END IF;
END //
DELIMITER ;
```

### Example 3: Maintain History (PostgreSQL)

```sql
-- PostgreSQL: Track changes before update
CREATE TABLE customer_history (
    history_id SERIAL PRIMARY KEY,
    customer_id INT NOT NULL,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE OR REPLACE FUNCTION save_customer_history()
RETURNS TRIGGER AS $$
BEGIN
    -- Save old values to history
    INSERT INTO customer_history (
        customer_id, first_name, last_name, email
    )
    VALUES (
        OLD.customer_id, OLD.first_name, OLD.last_name, OLD.email
    );
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_customers_before_update
BEFORE UPDATE ON customers
FOR EACH ROW
EXECUTE FUNCTION save_customer_history();
```

### Example 4: Calculate Derived Values (MySQL)

```sql
-- MySQL: Calculate discount before insert
DELIMITER //
CREATE TRIGGER trg_order_items_before_insert
BEFORE INSERT ON order_items
FOR EACH ROW
BEGIN
    DECLARE product_price DECIMAL(10,2);
    DECLARE discount_percent DECIMAL(5,2);
    
    -- Get product price
    SELECT price INTO product_price
    FROM products
    WHERE product_id = NEW.product_id;
    
    -- Calculate discount based on quantity
    SET discount_percent = CASE
        WHEN NEW.quantity >= 100 THEN 0.15
        WHEN NEW.quantity >= 50 THEN 0.10
        WHEN NEW.quantity >= 10 THEN 0.05
        ELSE 0.00
    END;
    
    -- Set unit price with discount
    SET NEW.unit_price = product_price * (1 - discount_percent);
END //
DELIMITER ;
```

---

## INSTEAD OF Triggers

INSTEAD OF triggers replace the DML operation, commonly used with views.

### Example 1: Updatable View (SQL Server)

```sql
-- SQL Server: Create view
CREATE VIEW vw_customer_orders AS
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name,
    c.email,
    o.order_id,
    o.order_date,
    o.total_amount,
    o.status
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id;

-- Create INSTEAD OF INSERT trigger
CREATE TRIGGER trg_vw_customer_orders_insert
ON vw_customer_orders
INSTEAD OF INSERT
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Insert into customers if new
    INSERT INTO customers (first_name, last_name, email)
    SELECT DISTINCT first_name, last_name, email
    FROM inserted i
    WHERE NOT EXISTS (
        SELECT 1 FROM customers c 
        WHERE c.email = i.email
    );
    
    -- Insert into orders
    INSERT INTO orders (customer_id, order_date, total_amount, status)
    SELECT 
        c.customer_id,
        i.order_date,
        i.total_amount,
        i.status
    FROM inserted i
    INNER JOIN customers c ON i.email = c.email;
END;
```

### Example 2: Complex View Update (SQL Server)

```sql
-- SQL Server: INSTEAD OF UPDATE trigger
CREATE TRIGGER trg_vw_customer_orders_update
ON vw_customer_orders
INSTEAD OF UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Update customers table
    UPDATE c
    SET 
        c.first_name = i.first_name,
        c.last_name = i.last_name,
        c.email = i.email
    FROM customers c
    INNER JOIN inserted i ON c.customer_id = i.customer_id
    WHERE EXISTS (
        SELECT 1 FROM deleted d 
        WHERE d.customer_id = i.customer_id
        AND (d.first_name != i.first_name 
             OR d.last_name != i.last_name 
             OR d.email != i.email)
    );
    
    -- Update orders table
    UPDATE o
    SET 
        o.order_date = i.order_date,
        o.total_amount = i.total_amount,
        o.status = i.status
    FROM orders o
    INNER JOIN inserted i ON o.order_id = i.order_id
    WHERE EXISTS (
        SELECT 1 FROM deleted d 
        WHERE d.order_id = i.order_id
        AND (d.order_date != i.order_date 
             OR d.total_amount != i.total_amount 
             OR d.status != i.status)
    );
END;
```

### Example 3: Partition View (SQL Server)

```sql
-- SQL Server: Distribute inserts across partitions
CREATE VIEW vw_all_orders AS
SELECT * FROM orders_2023
UNION ALL
SELECT * FROM orders_2024;

CREATE TRIGGER trg_vw_all_orders_insert
ON vw_all_orders
INSTEAD OF INSERT
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Insert into 2023 partition
    INSERT INTO orders_2023
    SELECT * FROM inserted
    WHERE YEAR(order_date) = 2023;
    
    -- Insert into 2024 partition
    INSERT INTO orders_2024
    SELECT * FROM inserted
    WHERE YEAR(order_date) = 2024;
END;
```

---

## DDL Triggers

DDL triggers fire in response to schema changes.

### Example 1: Prevent Table Drops (SQL Server)

```sql
-- SQL Server: Prevent dropping tables
CREATE TRIGGER trg_prevent_table_drop
ON DATABASE
FOR DROP_TABLE
AS
BEGIN
    PRINT 'Dropping tables is not allowed in this database';
    ROLLBACK;
END;

-- Test (will fail)
DROP TABLE test_table;
```

### Example 2: Audit Schema Changes (SQL Server)

```sql
-- SQL Server: Log DDL changes
CREATE TABLE ddl_audit_log (
    audit_id INT IDENTITY PRIMARY KEY,
    event_type VARCHAR(100),
    object_name VARCHAR(255),
    object_type VARCHAR(50),
    sql_command NVARCHAR(MAX),
    login_name VARCHAR(100),
    event_date DATETIME DEFAULT GETDATE()
);

CREATE TRIGGER trg_ddl_audit
ON DATABASE
FOR CREATE_TABLE, ALTER_TABLE, DROP_TABLE,
    CREATE_PROCEDURE, ALTER_PROCEDURE, DROP_PROCEDURE
AS
BEGIN
    SET NOCOUNT ON;
    
    DECLARE @data XML;
    SET @data = EVENTDATA();
    
    INSERT INTO ddl_audit_log (
        event_type,
        object_name,
        object_type,
        sql_command,
        login_name
    )
    VALUES (
        @data.value('(/EVENT_INSTANCE/EventType)[1]', 'VARCHAR(100)'),
        @data.value('(/EVENT_INSTANCE/ObjectName)[1]', 'VARCHAR(255)'),
        @data.value('(/EVENT_INSTANCE/ObjectType)[1]', 'VARCHAR(50)'),
        @data.value('(/EVENT_INSTANCE/TSQLCommand/CommandText)[1]', 'NVARCHAR(MAX)'),
        @data.value('(/EVENT_INSTANCE/LoginName)[1]', 'VARCHAR(100)')
    );
END;
```

### Example 3: Enforce Naming Convention (SQL Server)

```sql
-- SQL Server: Enforce table naming convention
CREATE TRIGGER trg_enforce_naming
ON DATABASE
FOR CREATE_TABLE
AS
BEGIN
    DECLARE @object_name VARCHAR(255);
    DECLARE @data XML;
    
    SET @data = EVENTDATA();
    SET @object_name = @data.value('(/EVENT_INSTANCE/ObjectName)[1]', 'VARCHAR(255)');
    
    -- Check if name starts with 'tbl_'
    IF @object_name NOT LIKE 'tbl_%'
    BEGIN
        PRINT 'Table names must start with tbl_';
        ROLLBACK;
    END
END;
```

---

## LOGON Triggers

LOGON triggers fire when a user logs into the database.

### Example 1: Restrict Login Times (SQL Server)

```sql
-- SQL Server: Restrict login to business hours
CREATE TRIGGER trg_restrict_login_time
ON ALL SERVER
FOR LOGON
AS
BEGIN
    DECLARE @login_time TIME = CAST(GETDATE() AS TIME);
    DECLARE @login_name VARCHAR(100) = ORIGINAL_LOGIN();
    
    -- Allow sysadmin at any time
    IF IS_SRVROLEMEMBER('sysadmin', @login_name) = 1
        RETURN;
    
    -- Restrict other users to business hours (8 AM - 6 PM)
    IF @login_time < '08:00:00' OR @login_time > '18:00:00'
    BEGIN
        ROLLBACK;
    END
END;
```

### Example 2: Audit Logins (SQL Server)

```sql
-- SQL Server: Log all login attempts
CREATE TABLE login_audit (
    audit_id INT IDENTITY PRIMARY KEY,
    login_name VARCHAR(100),
    login_time DATETIME,
    host_name VARCHAR(100),
    program_name VARCHAR(255)
);

CREATE TRIGGER trg_audit_logins
ON ALL SERVER
FOR LOGON
AS
BEGIN
    INSERT INTO master.dbo.login_audit (
        login_name,
        login_time,
        host_name,
        program_name
    )
    VALUES (
        ORIGINAL_LOGIN(),
        GETDATE(),
        HOST_NAME(),
        PROGRAM_NAME()
    );
END;
```

### Example 3: Limit Concurrent Connections (SQL Server)

```sql
-- SQL Server: Limit connections per user
CREATE TRIGGER trg_limit_connections
ON ALL SERVER
FOR LOGON
AS
BEGIN
    DECLARE @login_name VARCHAR(100) = ORIGINAL_LOGIN();
    DECLARE @connection_count INT;
    
    -- Count existing connections
    SELECT @connection_count = COUNT(*)
    FROM sys.dm_exec_sessions
    WHERE login_name = @login_name
    AND session_id != @@SPID;
    
    -- Limit to 3 concurrent connections
    IF @connection_count >= 3
    BEGIN
        PRINT 'Maximum concurrent connections exceeded';
        ROLLBACK;
    END
END;
```

---

## Trigger Execution Order

When multiple triggers exist on the same table and event, execution order matters.

### Setting Trigger Order (SQL Server)

```sql
-- SQL Server: Set trigger execution order
-- First trigger
EXEC sp_settriggerorder 
    @triggername = 'trg_first_trigger',
    @order = 'First',
    @stmttype = 'INSERT';

-- Last trigger
EXEC sp_settriggerorder 
    @triggername = 'trg_last_trigger',
    @order = 'Last',
    @stmttype = 'INSERT';

-- None (default order)
EXEC sp_settriggerorder 
    @triggername = 'trg_middle_trigger',
    @order = 'None',
    @stmttype = 'INSERT';
```

### Example: Ordered Triggers

```sql
-- SQL Server: Multiple triggers with order
CREATE TRIGGER trg_validate_data
ON orders
AFTER INSERT
AS
BEGIN
    -- Validation logic
    IF EXISTS (SELECT 1 FROM inserted WHERE total_amount < 0)
    BEGIN
        RAISERROR('Invalid amount', 16, 1);
        ROLLBACK;
    END
END;

CREATE TRIGGER trg_update_statistics
ON orders
AFTER INSERT
AS
BEGIN
    -- Update statistics
    UPDATE customer_stats
    SET order_count = order_count + 1
    FROM customer_stats cs
    INNER JOIN inserted i ON cs.customer_id = i.customer_id;
END;

CREATE TRIGGER trg_send_notification
ON orders
AFTER INSERT
AS
BEGIN
    -- Send notification (should run last)
    INSERT INTO notification_queue (message)
    SELECT 'New order: ' + CAST(order_id AS VARCHAR)
    FROM inserted;
END;

-- Set execution order
EXEC sp_settriggerorder 'trg_validate_data', 'First', 'INSERT';
EXEC sp_settriggerorder 'trg_send_notification', 'Last', 'INSERT';
```

---

## INSERTED and DELETED Tables

Special tables available in triggers containing affected rows.

### Understanding INSERTED and DELETED

```
┌──────────────────────────────────────────────────────────┐
│           INSERTED and DELETED TABLES                     │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  INSERT Operation:                                        │
│    INSERTED: Contains new rows                           │
│    DELETED:  Empty                                       │
│                                                           │
│  UPDATE Operation:                                        │
│    INSERTED: Contains new values                         │
│    DELETED:  Contains old values                         │
│                                                           │
│  DELETE Operation:                                        │
│    INSERTED: Empty                                       │
│    DELETED:  Contains deleted rows                       │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

### Example 1: Compare Old and New Values

```sql
-- SQL Server: Track significant price changes
CREATE TRIGGER trg_products_price_change
ON products
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Log significant price changes (>10%)
    INSERT INTO price_change_log (
        product_id,
        old_price,
        new_price,
        change_percent,
        changed_at
    )
    SELECT 
        i.product_id,
        d.price AS old_price,
        i.price AS new_price,
        ((i.price - d.price) / d.price * 100) AS change_percent,
        GETDATE()
    FROM inserted i
    INNER JOIN deleted d ON i.product_id = d.product_id
    WHERE ABS((i.price - d.price) / d.price) > 0.10;
END;
```

### Example 2: Multiple Row Handling

```sql
-- SQL Server: Handle multiple rows in trigger
CREATE TRIGGER trg_orders_status_change
ON orders
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Send notifications for status changes
    INSERT INTO notifications (customer_id, message, created_at)
    SELECT 
        i.customer_id,
        'Order #' + CAST(i.order_id AS VARCHAR) + 
        ' status changed from ' + d.status + ' to ' + i.status,
        GETDATE()
    FROM inserted i
    INNER JOIN deleted d ON i.order_id = d.order_id
    WHERE i.status != d.status;
    
    -- Update customer statistics
    UPDATE cs
    SET 
        completed_orders = cs.completed_orders + 
            (SELECT COUNT(*) FROM inserted WHERE status = 'completed'),
        cancelled_orders = cs.cancelled_orders + 
            (SELECT COUNT(*) FROM inserted WHERE status = 'cancelled')
    FROM customer_stats cs
    WHERE cs.customer_id IN (SELECT customer_id FROM inserted);
END;
```

### Example 3: Conditional Logic Based on Changes

```sql
-- SQL Server: Different actions based on what changed
CREATE TRIGGER trg_customers_update
ON customers
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Email changed
    IF UPDATE(email)
    BEGIN
        INSERT INTO email_verification_queue (customer_id, new_email)
        SELECT customer_id, email
        FROM inserted;
    END
    
    -- Phone changed
    IF UPDATE(phone)
    BEGIN
        INSERT INTO phone_verification_queue (customer_id, new_phone)
        SELECT customer_id, phone
        FROM inserted;
    END
    
    -- Address changed
    IF UPDATE(address_line1) OR UPDATE(city) OR UPDATE(state)
    BEGIN
        INSERT INTO address_validation_queue (customer_id)
        SELECT customer_id
        FROM inserted;
    END
END;
```

---

## Trigger Management

### Viewing Triggers

```sql
-- MySQL: List all triggers
SHOW TRIGGERS;

-- MySQL: Show trigger definition
SHOW CREATE TRIGGER trg_customers_after_update;

-- SQL Server: List all triggers
SELECT 
    t.name AS trigger_name,
    OBJECT_NAME(t.parent_id) AS table_name,
    t.is_disabled,
    t.create_date,
    t.modify_date
FROM sys.triggers t
WHERE t.parent_class = 1  -- Object triggers
ORDER BY table_name, trigger_name;

-- SQL Server: Get trigger definition
SELECT 
    t.name AS trigger_name,
    m.definition
FROM sys.triggers t
INNER JOIN sys.sql_modules m ON t.object_id = m.object_id
WHERE t.name = 'trg_customers_after_update';

-- PostgreSQL: List triggers
SELECT 
    trigger_name,
    event_manipulation,
    event_object_table,
    action_statement
FROM information_schema.triggers
WHERE trigger_schema = 'public'
ORDER BY event_object_table, trigger_name;
```

### Enabling/Disabling Triggers

```sql
-- SQL Server: Disable trigger
DISABLE TRIGGER trg_customers_after_update ON customers;

-- SQL Server: Enable trigger
ENABLE TRIGGER trg_customers_after_update ON customers;

-- SQL Server: Disable all triggers on table
DISABLE TRIGGER ALL ON customers;

-- SQL Server: Enable all triggers on table
ENABLE TRIGGER ALL ON customers;

-- MySQL: Drop and recreate to disable
DROP TRIGGER IF EXISTS trg_customers_after_update;
```

### Dropping Triggers

```sql
-- MySQL
DROP TRIGGER IF EXISTS trg_customers_after_update;

-- SQL Server
DROP TRIGGER trg_customers_after_update;

-- PostgreSQL
DROP TRIGGER trg_customers_after_update ON customers;
```

### Modifying Triggers

```sql
-- SQL Server: ALTER TRIGGER
ALTER TRIGGER trg_customers_after_update
ON customers
AFTER UPDATE
AS
BEGIN
    -- Modified logic here
END;

-- MySQL: Must drop and recreate
DROP TRIGGER IF EXISTS trg_customers_after_update;

DELIMITER //
CREATE TRIGGER trg_customers_after_update
AFTER UPDATE ON customers
FOR EACH ROW
BEGIN
    -- New logic here
END //
DELIMITER ;
```

---

## Best Practices

### 1. Keep Triggers Simple and Fast

```sql
-- ❌ Bad: Complex logic in trigger
CREATE TRIGGER trg_complex
AFTER INSERT ON orders
AS
BEGIN
    -- Multiple complex queries
    -- Loops and cursors
    -- External API calls
END;

-- ✅ Good: Simple trigger, complex logic in procedure
CREATE TRIGGER trg_simple
AFTER INSERT ON orders
AS
BEGIN
    -- Just insert into queue
    INSERT INTO order_processing_queue
    SELECT order_id FROM inserted;
END;

-- Process queue asynchronously
CREATE PROCEDURE process_order_queue
AS
BEGIN
    -- Complex logic here
END;
```

### 2. Avoid Recursive Triggers

```sql
-- ❌ Bad: Can cause infinite recursion
CREATE TRIGGER trg_recursive
AFTER UPDATE ON products
AS
BEGIN
    UPDATE products
    SET updated_at = GETDATE()
    WHERE product_id IN (SELECT product_id FROM inserted);
    -- This triggers itself again!
END;

-- ✅ Good: Prevent recursion
CREATE TRIGGER trg_no_recursion
AFTER UPDATE ON products
AS
BEGIN
    IF TRIGGER_NESTLEVEL() > 1
        RETURN;
    
    -- Safe logic here
END;
```

### 3. Handle Multiple Rows

```sql
-- ❌ Bad: Assumes single row
CREATE TRIGGER trg_single_row
AFTER INSERT ON orders
AS
BEGIN
    DECLARE @order_id INT;
    SELECT @order_id = order_id FROM inserted;  -- Only gets one row!
    
    -- Process @order_id
END;

-- ✅ Good: Handle multiple rows
CREATE TRIGGER trg_multiple_rows
AFTER INSERT ON orders
AS
BEGIN
    -- Process all rows
    INSERT INTO order_notifications (order_id, message)
    SELECT 
        order_id,
        'New order created'
    FROM inserted;
END;
```

### 4. Use Appropriate Trigger Type

```sql
-- ✅ Good: Use BEFORE for validation
CREATE TRIGGER trg_validate_before
BEFORE INSERT ON products
FOR EACH ROW
BEGIN
    IF NEW.price < 0 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Price cannot be negative';
    END IF;
END;

-- ✅ Good: Use AFTER for auditing
CREATE TRIGGER trg_audit_after
AFTER UPDATE ON customers
FOR EACH ROW
BEGIN
    INSERT INTO audit_log (...)
    VALUES (...);
END;

-- ✅ Good: Use INSTEAD OF for complex views
CREATE TRIGGER trg_view_instead_of
INSTEAD OF INSERT ON vw_customer_orders
AS
BEGIN
    -- Custom insert logic
END;
```

### 5. Document Triggers

```sql
-- ✅ Good: Well-documented trigger
/*
 * Trigger: trg_orders_after_insert
 * Purpose: Update customer statistics and inventory after order creation
 * Tables Affected: customer_stats, products
 * Dependencies: None
 * Author: John Doe
 * Created: 2023-06-01
 * Modified: 2023-06-15
 */
CREATE TRIGGER trg_orders_after_insert
AFTER INSERT ON orders
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Update customer order count
    UPDATE cs
    SET order_count = order_count + 1,
        last_order_date = GETDATE()
    FROM customer_stats cs
    INNER JOIN inserted i ON cs.customer_id = i.customer_id;
    
    -- Update product inventory
    UPDATE p
    SET stock_quantity = stock_quantity - oi.quantity
    FROM products p
    INNER JOIN order_items oi ON p.product_id = oi.product_id
    INNER JOIN inserted i ON oi.order_id = i.order_id;
END;
```

### 6. Use SET NOCOUNT ON (SQL Server)

```sql
-- ✅ Good: Prevent extra messages
CREATE TRIGGER trg_with_nocount
AFTER INSERT ON orders
AS
BEGIN
    SET NOCOUNT ON;  -- Prevents "X rows affected" messages
    
    -- Trigger logic
END;
```

### 7. Handle Errors Properly

```sql
-- ✅ Good: Proper error handling
CREATE TRIGGER trg_with_error_handling
AFTER INSERT ON orders
AS
BEGIN
    SET NOCOUNT ON;
    
    BEGIN TRY
        -- Trigger logic
        UPDATE customer_stats
        SET order_count = order_count + 1
        FROM customer_stats cs
        INNER JOIN inserted i ON cs.customer_id = i.customer_id;
        
    END TRY
    BEGIN CATCH
        -- Log error
        INSERT INTO error_log (error_message, error_date)
        VALUES (ERROR_MESSAGE(), GETDATE());
        
        -- Re-throw error
        THROW;
    END CATCH
END;
```

### 8. Consider Performance Impact

```sql
-- ⚠️ Triggers add overhead to DML operations

-- ✅ Good: Minimize trigger impact
CREATE TRIGGER trg_optimized
AFTER INSERT ON orders
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Use efficient queries
    -- Avoid cursors
    -- Minimize table scans
    -- Use appropriate indexes
    
    -- Batch operations when possible
    UPDATE customer_stats
    SET order_count = order_count + order_counts.cnt
    FROM customer_stats cs
    INNER JOIN (
        SELECT customer_id, COUNT(*) as cnt
        FROM inserted
        GROUP BY customer_id
    ) order_counts ON cs.customer_id = order_counts.customer_id;
END;
```

### 9. Test Triggers Thoroughly

```sql
-- Test single row operations
INSERT INTO orders (customer_id, total_amount) 
VALUES (1, 100.00);

-- Test multiple row operations
INSERT INTO orders (customer_id, total_amount)
VALUES (1, 100.00), (2, 200.00), (3, 300.00);

-- Test edge cases
INSERT INTO orders (customer_id, total_amount) 
VALUES (999999, -100.00);  -- Invalid data

-- Test rollback scenarios
BEGIN TRANSACTION;
INSERT INTO orders (customer_id, total_amount) 
VALUES (1, 100.00);
ROLLBACK;

-- Verify trigger effects
SELECT * FROM audit_log;
SELECT * FROM customer_stats;
```

### 10. Avoid Triggers When Possible

```sql
-- ❌ Sometimes triggers are overkill

-- ✅ Consider alternatives:
-- 1. Computed columns
ALTER TABLE orders
ADD total_with_tax AS (total_amount * 1.08);

-- 2. Check constraints
ALTER TABLE products
ADD CONSTRAINT chk_price CHECK (price >= 0);

-- 3. Foreign keys with CASCADE
ALTER TABLE orders
ADD CONSTRAINT fk_customer
FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
ON DELETE CASCADE;

-- 4. Application logic
-- Handle in application code when appropriate

-- 5. Stored procedures
-- Encapsulate logic in procedures instead
```

---

## Summary

This section covered:
- ✅ DML triggers (AFTER, BEFORE, INSTEAD OF)
- ✅ DDL triggers for schema changes
- ✅ LOGON triggers for access control
- ✅ Trigger execution order
- ✅ INSERTED and DELETED tables
- ✅ Trigger management operations
- ✅ Best practices and performance considerations
- ✅ Common use cases and patterns
- ✅ Error handling in triggers
- ✅ Testing strategies

**Next:** [Transactions](../13-transactions/README.md)

---

[← Back to Main](../README.md) | [Next: Transactions →](../13-transactions/README.md)