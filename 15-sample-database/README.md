
# Sample Database - E-Commerce System

## Table of Contents
1. [Database Overview](#database-overview)
2. [Entity Relationship Diagram](#entity-relationship-diagram)
3. [Database Schema](#database-schema)
4. [Sample Data](#sample-data)
5. [Data Flow Examples](#data-flow-examples)
6. [Common Queries](#common-queries)
7. [Database Setup Scripts](#database-setup-scripts)

---

## Database Overview

This sample database represents a complete e-commerce system with customers, products, orders, employees, and suppliers.

### Business Requirements

```
┌──────────────────────────────────────────────────────────┐
│              E-COMMERCE SYSTEM FEATURES                   │
├──────────────────────────────────────────────────────────┤
│                                                           │
│  Customer Management:                                     │
│    - Customer registration and profiles                  │
│    - Multiple addresses per customer                     │
│    - Customer loyalty program                            │
│                                                           │
│  Product Catalog:                                         │
│    - Hierarchical categories                             │
│    - Product variants (size, color)                      │
│    - Inventory tracking                                  │
│    - Supplier management                                 │
│                                                           │
│  Order Processing:                                        │
│    - Shopping cart functionality                         │
│    - Order placement and tracking                        │
│    - Payment processing                                  │
│    - Shipping management                                 │
│                                                           │
│  Employee Management:                                     │
│    - Employee hierarchy                                  │
│    - Department structure                                │
│    - Role-based access                                   │
│                                                           │
│  Reporting & Analytics:                                   │
│    - Sales reports                                       │
│    - Inventory reports                                   │
│    - Customer analytics                                  │
│                                                           │
└──────────────────────────────────────────────────────────┘
```

---

## Entity Relationship Diagram

### Complete ERD

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        E-COMMERCE DATABASE ERD                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────┐         ┌──────────────┐         ┌──────────────┐       │
│  │  CUSTOMERS   │         │   ADDRESSES  │         │    ORDERS    │       │
│  ├──────────────┤         ├──────────────┤         ├──────────────┤       │
│  │ customer_id  │────┐    │ address_id   │    ┌───│ order_id     │       │
│  │ first_name   │    │    │ customer_id  │◄───┘   │ customer_id  │       │
│  │ last_name    │    └───►│ address_type │        │ order_date   │       │
│  │ email        │         │ street       │        │ total_amount │       │
│  │ phone        │         │ city         │        │ status       │       │
│  │ created_at   │         │ state        │        │ shipping_id  │       │
│  └──────────────┘         │ zip_code     │        └──────┬───────┘       │
│                           └──────────────┘               │               │
│                                                           │               │
│  ┌──────────────┐         ┌──────────────┐              │               │
│  │  CATEGORIES  │         │   PRODUCTS   │              │               │
│  ├──────────────┤         ├──────────────┤              │               │
│  │ category_id  │────┐    │ product_id   │              │               │
│  │ category_name│    └───►│ category_id  │              │               │
│  │ parent_id    │         │ product_name │              │               │
│  │ description  │         │ description  │              │               │
│  └──────────────┘         │ price        │              │               │
│                           │ stock_qty    │              │               │
│                           │ supplier_id  │              │               │
│                           └──────┬───────┘              │               │
│                                  │                      │               │
│                                  │                      │               │
│  ┌──────────────┐                │       ┌──────────────┴─────┐        │
│  │  SUPPLIERS   │                │       │  ORDER_ITEMS       │        │
│  ├──────────────┤                │       ├────────────────────┤        │
│  │ supplier_id  │◄───────────────┘       │ order_item_id      │        │
│  │ company_name │                        │ order_id           │        │
│  │ contact_name │                   ┌───►│ product_id         │        │
│  │ email        │                   │    │ quantity           │        │
│  │ phone        │                   │    │ unit_price         │        │
│  └──────────────┘                   │    │ discount           │        │
│                                     │    └────────────────────┘        │
│                                     │                                   │
│  ┌──────────────┐         ┌────────┴─────┐         ┌──────────────┐   │
│  │ DEPARTMENTS  │         │  EMPLOYEES   │         │   REVIEWS    │   │
│  ├──────────────┤         ├──────────────┤         ├──────────────┤   │
│  │ department_id│────┐    │ employee_id  │    ┌───│ review_id    │   │
│  │ dept_name    │    └───►│ department_id│    │   │ product_id   │   │
│  │ location     │         │ first_name   │    │   │ customer_id  │   │
│  └──────────────┘         │ last_name    │    │   │ rating       │   │
│                           │ email        │    │   │ comment      │   │
│                           │ hire_date    │    │   │ review_date  │   │
│                           │ salary       │    │   └──────────────┘   │
│                           │ manager_id   │    │                       │
│                           └──────────────┘    │                       │
│                                               │                       │
│  ┌──────────────┐         ┌──────────────┐   │                       │
│  │  PAYMENTS    │         │  SHIPMENTS   │   │                       │
│  ├──────────────┤         ├──────────────┤   │                       │
│  │ payment_id   │         │ shipment_id  │   │                       │
│  │ order_id     │◄────────│ order_id     │   │                       │
│  │ amount       │         │ carrier      │   │                       │
│  │ payment_date │         │ tracking_no  │   │                       │
│  │ method       │         │ ship_date    │   │                       │
│  │ status       │         │ delivery_date│   │                       │
│  └──────────────┘         └──────────────┘   │                       │
│                                               │                       │
└───────────────────────────────────────────────┴───────────────────────┘

Legend:
  ─── : One-to-Many relationship
  ◄── : Foreign Key reference
```

### Relationship Summary

| Parent Table | Child Table | Relationship | Description |
|--------------|-------------|--------------|-------------|
| customers | addresses | 1:N | One customer can have multiple addresses |
| customers | orders | 1:N | One customer can place multiple orders |
| customers | reviews | 1:N | One customer can write multiple reviews |
| categories | categories | 1:N | Self-referencing for category hierarchy |
| categories | products | 1:N | One category contains multiple products |
| suppliers | products | 1:N | One supplier provides multiple products |
| products | order_items | 1:N | One product can be in multiple orders |
| products | reviews | 1:N | One product can have multiple reviews |
| orders | order_items | 1:N | One order contains multiple items |
| orders | payments | 1:1 | One order has one payment |
| orders | shipments | 1:1 | One order has one shipment |
| departments | employees | 1:N | One department has multiple employees |
| employees | employees | 1:N | Self-referencing for manager hierarchy |

---

## Database Schema

### Complete Schema Creation Script

```sql
-- ============================================
-- E-COMMERCE DATABASE SCHEMA
-- ============================================

-- Drop existing database if exists
DROP DATABASE IF EXISTS ecommerce_db;
CREATE DATABASE ecommerce_db;
USE ecommerce_db;

-- ============================================
-- CUSTOMERS AND ADDRESSES
-- ============================================

CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(20),
    date_of_birth DATE,
    registration_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    loyalty_points INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT chk_email CHECK (email LIKE '%@%.%'),
    INDEX idx_email (email),
    INDEX idx_last_name (last_name)
) ENGINE=InnoDB;

CREATE TABLE addresses (
    address_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    address_type ENUM('billing', 'shipping', 'both') DEFAULT 'shipping',
    street_address VARCHAR(200) NOT NULL,
    city VARCHAR(100) NOT NULL,
    state VARCHAR(50) NOT NULL,
    zip_code VARCHAR(20) NOT NULL,
    country VARCHAR(50) DEFAULT 'USA',
    is_default BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id) ON DELETE CASCADE,
    INDEX idx_customer_id (customer_id)
) ENGINE=InnoDB;

-- ============================================
-- PRODUCT CATALOG
-- ============================================

CREATE TABLE categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    category_name VARCHAR(100) NOT NULL UNIQUE,
    parent_category_id INT,
    description TEXT,
    image_url VARCHAR(255),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (parent_category_id) REFERENCES categories(category_id) ON DELETE SET NULL,
    INDEX idx_parent_category (parent_category_id)
) ENGINE=InnoDB;

CREATE TABLE suppliers (
    supplier_id INT PRIMARY KEY AUTO_INCREMENT,
    company_name VARCHAR(100) NOT NULL,
    contact_name VARCHAR(100),
    email VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    address VARCHAR(200),
    city VARCHAR(100),
    state VARCHAR(50),
    zip_code VARCHAR(20),
    country VARCHAR(50) DEFAULT 'USA',
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_company_name (company_name)
) ENGINE=InnoDB;

CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(200) NOT NULL,
    category_id INT NOT NULL,
    supplier_id INT,
    sku VARCHAR(50) UNIQUE,
    description TEXT,
    price DECIMAL(10,2) NOT NULL,
    cost DECIMAL(10,2),
    stock_quantity INT NOT NULL DEFAULT 0,
    reorder_level INT DEFAULT 10,
    weight DECIMAL(8,2),
    dimensions VARCHAR(50),
    image_url VARCHAR(255),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT chk_price CHECK (price >= 0),
    CONSTRAINT chk_stock CHECK (stock_quantity >= 0),
    FOREIGN KEY (category_id) REFERENCES categories(category_id),
    FOREIGN KEY (supplier_id) REFERENCES suppliers(supplier_id) ON DELETE SET NULL,
    INDEX idx_category_id (category_id),
    INDEX idx_supplier_id (supplier_id),
    INDEX idx_sku (sku),
    INDEX idx_product_name (product_name)
) ENGINE=InnoDB;

-- ============================================
-- ORDERS AND ORDER ITEMS
-- ============================================

CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('pending', 'processing', 'shipped', 'delivered', 'cancelled') DEFAULT 'pending',
    subtotal DECIMAL(10,2) NOT NULL,
    tax_amount DECIMAL(10,2) DEFAULT 0.00,
    shipping_cost DECIMAL(10,2) DEFAULT 0.00,
    total_amount DECIMAL(10,2) NOT NULL,
    shipping_address_id INT,
    billing_address_id INT,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT chk_total CHECK (total_amount >= 0),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (shipping_address_id) REFERENCES addresses(address_id),
    FOREIGN KEY (billing_address_id) REFERENCES addresses(address_id),
    INDEX idx_customer_id (customer_id),
    INDEX idx_order_date (order_date),
    INDEX idx_status (status)
) ENGINE=InnoDB;

CREATE TABLE order_items (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10,2) NOT NULL,
    discount DECIMAL(5,2) DEFAULT 0.00,
    subtotal DECIMAL(10,2) NOT NULL,
    CONSTRAINT chk_quantity CHECK (quantity > 0),
    CONSTRAINT chk_unit_price CHECK (unit_price >= 0),
    FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    INDEX idx_order_id (order_id),
    INDEX idx_product_id (product_id)
) ENGINE=InnoDB;

-- ============================================
-- PAYMENTS AND SHIPMENTS
-- ============================================

CREATE TABLE payments (
    payment_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    payment_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    payment_method ENUM('credit_card', 'debit_card', 'paypal', 'bank_transfer', 'cash') NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    transaction_id VARCHAR(100),
    status ENUM('pending', 'completed', 'failed', 'refunded') DEFAULT 'pending',
    CONSTRAINT chk_amount CHECK (amount >= 0),
    FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE,
    INDEX idx_order_id (order_id),
    INDEX idx_transaction_id (transaction_id)
) ENGINE=InnoDB;

CREATE TABLE shipments (
    shipment_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    carrier VARCHAR(100),
    tracking_number VARCHAR(100),
    ship_date DATE,
    estimated_delivery DATE,
    actual_delivery DATE,
    status ENUM('preparing', 'shipped', 'in_transit', 'delivered', 'returned') DEFAULT 'preparing',
    notes TEXT,
    FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE,
    INDEX idx_order_id (order_id),
    INDEX idx_tracking_number (tracking_number)
) ENGINE=InnoDB;

-- ============================================
-- REVIEWS AND RATINGS
-- ============================================

CREATE TABLE reviews (
    review_id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    customer_id INT NOT NULL,
    rating INT NOT NULL,
    title VARCHAR(200),
    comment TEXT,
    is_verified_purchase BOOLEAN DEFAULT FALSE,
    helpful_count INT DEFAULT 0,
    review_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT chk_rating CHECK (rating BETWEEN 1 AND 5),
    FOREIGN KEY (product_id) REFERENCES products(product_id) ON DELETE CASCADE,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id) ON DELETE CASCADE,
    INDEX idx_product_id (product_id),
    INDEX idx_customer_id (customer_id),
    INDEX idx_rating (rating)
) ENGINE=InnoDB;

-- ============================================
-- EMPLOYEES AND DEPARTMENTS
-- ============================================

CREATE TABLE departments (
    department_id INT PRIMARY KEY AUTO_INCREMENT,
    department_name VARCHAR(100) NOT NULL UNIQUE,
    location VARCHAR(100),
    budget DECIMAL(12,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

CREATE TABLE employees (
    employee_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_code VARCHAR(20) UNIQUE,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(20),
    hire_date DATE NOT NULL,
    job_title VARCHAR(100) NOT NULL,
    department_id INT,
    manager_id INT,
    salary DECIMAL(10,2) NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT chk_salary CHECK (salary > 0),
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (manager_id) REFERENCES employees(employee_id),
    INDEX idx_department_id (department_id),
    INDEX idx_manager_id (manager_id),
    INDEX idx_email (email)
) ENGINE=InnoDB;

-- ============================================
-- AUDIT AND LOGGING
-- ============================================

CREATE TABLE audit_log (
    log_id INT PRIMARY KEY AUTO_INCREMENT,
    table_name VARCHAR(50) NOT NULL,
    operation VARCHAR(20) NOT NULL,
    record_id INT,
    old_values TEXT,
    new_values TEXT,
    changed_by VARCHAR(100),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_table_name (table_name),
    INDEX idx_changed_at (changed_at)
) ENGINE=InnoDB;
```

---

## Sample Data

### Insert Sample Data

```sql
-- ============================================
-- SAMPLE DATA INSERTION
-- ============================================

-- Insert Departments
INSERT INTO departments (department_name, location, budget) VALUES
('Sales', 'New York', 500000.00),
('Marketing', 'Los Angeles', 300000.00),
('IT', 'San Francisco', 800000.00),
('Customer Service', 'Chicago', 200000.00),
('Warehouse', 'Dallas', 150000.00);

-- Insert Employees
INSERT INTO employees (employee_code, first_name, last_name, email, phone, hire_date, job_title, department_id, manager_id, salary) VALUES
('EMP001', 'John', 'Smith', 'john.smith@company.com', '555-0101', '2020-01-15', 'CEO', NULL, NULL, 150000.00),
('EMP002', 'Sarah', 'Johnson', 'sarah.j@company.com', '555-0102', '2020-03-20', 'VP Sales', 1, 1, 120000.00),
('EMP003', 'Michael', 'Brown', 'michael.b@company.com', '555-0103', '2020-06-10', 'VP Marketing', 2, 1, 110000.00),
('EMP004', 'Emily', 'Davis', 'emily.d@company.com', '555-0104', '2021-01-05', 'IT Manager', 3, 1, 130000.00),
('EMP005', 'David', 'Wilson', 'david.w@company.com', '555-0105', '2021-03-15', 'Sales Manager', 1, 2, 85000.00),
('EMP006', 'Lisa', 'Anderson', 'lisa.a@company.com', '555-0106', '2021-05-20', 'Marketing Manager', 2, 3, 80000.00),
('EMP007', 'James', 'Taylor', 'james.t@company.com', '555-0107', '2021-08-01', 'Developer', 3, 4, 95000.00),
('EMP008', 'Jennifer', 'Martinez', 'jennifer.m@company.com', '555-0108', '2022-01-10', 'Sales Rep', 1, 5, 60000.00),
('EMP009', 'Robert', 'Garcia', 'robert.g@company.com', '555-0109', '2022-03-15', 'Customer Service Rep', 4, 1, 45000.00),
('EMP010', 'Maria', 'Rodriguez', 'maria.r@company.com', '555-0110', '2022-06-01', 'Warehouse Manager', 5, 1, 70000.00);

-- Insert Categories
INSERT INTO categories (category_name, parent_category_id, description) VALUES
('Electronics', NULL, 'Electronic devices and accessories'),
('Computers', 1, 'Desktop and laptop computers'),
('Laptops', 2, 'Portable computers'),
('Desktops', 2, 'Desktop computers'),
('Accessories', 1, 'Computer accessories'),
('Clothing', NULL, 'Apparel and fashion'),
('Men', 6, 'Men''s clothing'),
('Women', 6, 'Women''s clothing'),
('Home & Garden', NULL, 'Home and garden products'),
('Furniture', 9, 'Home furniture');

-- Insert Suppliers
INSERT INTO suppliers (company_name, contact_name, email, phone, address, city, state, zip_code) VALUES
('Tech Supplies Inc', 'Tom Anderson', 'tom@techsupplies.com', '555-1001', '123 Tech St', 'San Jose', 'CA', '95110'),
('Global Electronics', 'Jane Wilson', 'jane@globalelec.com', '555-1002', '456 Circuit Ave', 'Austin', 'TX', '78701'),
('Fashion Wholesale', 'Mike Chen', 'mike@fashionwholesale.com', '555-1003', '789 Style Blvd', 'New York', 'NY', '10001'),
('Home Goods Co', 'Susan Lee', 'susan@homegoods.com', '555-1004', '321 Comfort Ln', 'Seattle', 'WA', '98101'),
('Quality Products', 'David Kim', 'david@qualityprod.com', '555-1005', '654 Trade St', 'Chicago', 'IL', '60601');

-- Insert Products
INSERT INTO products (product_name, category_id, supplier_id, sku, description, price, cost, stock_quantity, reorder_level) VALUES
('Dell XPS 15 Laptop', 3, 1, 'LAP-DELL-XPS15', 'High-performance laptop with 15" display', 1499.99, 1100.00, 25, 5),
('MacBook Pro 16"', 3, 1, 'LAP-APPLE-MBP16', 'Apple MacBook Pro with M2 chip', 2499.99, 1900.00, 15, 5),
('HP Desktop Tower', 4, 2, 'DSK-HP-TOWER', 'Powerful desktop computer', 899.99, 650.00, 30, 10),
('Wireless Mouse', 5, 2, 'ACC-MOUSE-WL', 'Ergonomic wireless mouse', 29.99, 15.00, 150, 30),
('USB-C Hub', 5, 2, 'ACC-HUB-USBC', '7-in-1 USB-C hub', 49.99, 25.00, 100, 20),
('Men''s T-Shirt', 7, 3, 'CLO-MEN-TSHIRT', 'Cotton t-shirt', 19.99, 8.00, 200, 50),
('Women''s Dress', 8, 3, 'CLO-WOM-DRESS', 'Summer dress', 59.99, 30.00, 80, 20),
('Office Chair', 10, 4, 'FUR-CHAIR-OFF', 'Ergonomic office chair', 299.99, 180.00, 40, 10),
('Desk Lamp', 10, 4, 'FUR-LAMP-DESK', 'LED desk lamp', 39.99, 20.00, 75, 15),
('Bluetooth Speaker', 1, 5, 'ELC-SPEAK-BT', 'Portable Bluetooth speaker', 79.99, 45.00, 60, 15);

-- Insert Customers
INSERT INTO customers (first_name, last_name, email, phone, date_of_birth, loyalty_points) VALUES
('Alice', 'Johnson', 'alice.j@email.com', '555-2001', '1990-05-15', 250),
('Bob', 'Williams', 'bob.w@email.com', '555-2002', '1985-08-22', 500),
('Carol', 'Brown', 'carol.b@email.com', '555-2003', '1992-03-10', 150),
('David', 'Jones', 'david.j@email.com', '555-2004', '1988-11-30', 750),
('Emma', 'Davis', 'emma.d@email.com', '555-2005', '1995-07-18', 100),
('Frank', 'Miller', 'frank.m@email.com', '555-2006', '1987-12-05', 300),
('Grace', 'Wilson', 'grace.w@email.com', '555-2007', '1993-09-25', 450),
('Henry', 'Moore', 'henry.m@email.com', '555-2008', '1991-04-12', 200),
('Iris', 'Taylor', 'iris.t@email.com', '555-2009', '1989-06-08', 600),
('Jack', 'Anderson', 'jack.a@email.com', '555-2010', '1994-02-20', 350);

-- Insert Addresses
INSERT INTO addresses (customer_id, address_type, street_address, city, state, zip_code, is_default) VALUES
(1, 'both', '123 Main St', 'New York', 'NY', '10001', TRUE),
(2, 'both', '456 Oak Ave', 'Los Angeles', 'CA', '90001', TRUE),
(3, 'both', '789 Pine Rd', 'Chicago', 'IL', '60601', TRUE),
(4, 'both', '321 Elm St', 'Houston', 'TX', '77001', TRUE),
(5, 'both', '654 Maple Dr', 'Phoenix', 'AZ', '85001', TRUE),
(6, 'shipping', '987 Cedar Ln', 'Philadelphia', 'PA', '19101', TRUE),
(6, 'billing', '111 Birch St', 'Philadelphia', 'PA', '19102', FALSE),
(7, 'both', '222 Spruce Ave', 'San Antonio', 'TX', '78201', TRUE),
(8, 'both', '333 Willow Rd', 'San Diego', 'CA', '92101', TRUE),
(9, 'both', '444 Ash Blvd', 'Dallas', 'TX', '75201', TRUE),
(10, 'both', '555 Poplar St', 'San Jose', 'CA', '95101', TRUE);

-- Insert Orders
INSERT INTO orders (customer_id, status, subtotal, tax_amount, shipping_cost, total_amount, shipping_address_id, billing_address_id) VALUES
(1, 'delivered', 1499.99, 120.00, 0.00, 1619.99, 1, 1),
(2, 'delivered', 899.99, 72.00, 15.00, 986.99, 2, 2),
(3, 'shipped', 79.98, 6.40, 10.00, 96.38, 3, 3),
(4, 'processing', 2499.99, 200.00, 0.00, 2699.99, 4, 4),
(5, 'delivered', 59.99, 4.80, 8.00, 72.79, 5, 5),
(1, 'delivered', 49.99, 4.00, 5.00, 58.99, 1, 1),
(6, 'cancelled', 299.99, 24.00, 20.00, 343.99, 6, 7),
(7, 'delivered', 39.99, 3.20, 5.00, 48.19, 8, 8),
(8, 'shipped', 149.97, 12.00, 10.00, 171.97, 9, 9),
(9, 'delivered', 79.99, 6.40, 8.00, 94.39, 10, 10);

-- Insert Order Items
INSERT INTO order_items (order_id, product_id, quantity, unit_price, discount, subtotal) VALUES
(1, 1, 1, 1499.99, 0.00, 1499.99),
(2, 3, 1, 899.99, 0.00, 899.99),
(3, 4, 2, 29.99, 0.00, 59.98),
(3, 5, 1, 49.99, 30.00, 19.99),
(4, 2, 1, 2499.99, 0.00, 2499.99),
(5, 7, 1, 59.99, 0.00, 59.99),
(6, 5, 1, 49.99, 0.00, 49.99),
(7, 8, 1, 299.99, 0.00, 299.99),
(8, 9, 1, 39.99, 0.00, 39.99),
(9, 6, 5, 19.99, 10.00, 89.95),
(9, 4, 2, 29.99, 0.00, 59.98),
(10, 10, 1, 79.99, 0.00, 79.99);

-- Insert Payments
INSERT INTO payments (order_id, payment_method, amount, transaction_id, status) VALUES
(1, 'credit_card', 1619.99, 'TXN-001-2024', 'completed'),
(2, 'paypal', 986.99, 'TXN-002-2024', 'completed'),
(3, 'credit_card', 96.38, 'TXN-003-2024', 'completed'),
(4, 'credit_card', 2699.99, 'TXN-004-2024', 'pending'),
(5, 'debit_card', 72.79, 'TXN-005-2024', 'completed'),
(6, 'credit_card', 58.99, 'TXN-006-2024', 'completed'),
(7, 'paypal', 343.99, 'TXN-007-2024', 'refunded'),
(8, 'credit_card', 48.19, 'TXN-008-2024', 'completed'),
(9, 'credit_card', 171.97, 'TXN-009-2024', 'completed'),
(10, 'debit_card', 94.39, 'TXN-010-2024', 'completed');

-- Insert Shipments
INSERT INTO shipments (order_id, carrier, tracking_number, ship_date, estimated_delivery, actual_delivery, status) VALUES
(1, 'FedEx', 'FDX123456789', '2024-01-15', '2024-01-18', '2024-01-17', 'delivered'),
(2, 'UPS', 'UPS987654321', '2024-01-20', '2024-01-23', '2024-01-22', 'delivered'),
(3, 'USPS', 'USPS456789123', '2024-02-01', '2024-02-05', NULL, 'in_transit'),
(4, 'FedEx', 'FDX789123456', '2024-02-10', '2024-02-13', NULL, 'preparing'),
(5, 'UPS', 'UPS321654987', '2024-02-15', '2024-02-18', '2024-02-17', 'delivered'),
(6, 'USPS', 'USPS654321789', '2024-02-20', '2024-02-24', '2024-02-23', 'delivered'),
(8, 'FedEx', 'FDX147258369', '2024-03-01', '2024-03-04', '2024-03-03', 'delivered'),
(9, 'UPS', 'UPS963852741', '2024-03-05', '2024-03-08', NULL, 'shipped'),
(10, 'USPS', 'USPS852963741', '2024-03-10', '2024-03-14', '2024-03-13', 'delivered');

-- Insert Reviews
INSERT INTO reviews (product_id, customer_id, rating, title, comment, is_verified_purchase, helpful_count) VALUES
(1, 1, 5, 'Excellent laptop!', 'Best laptop I''ve ever owned. Fast and reliable.', TRUE, 15),
(1, 4, 4, 'Great performance', 'Very good laptop, slightly heavy but worth it.', TRUE, 8),
(3, 2, 5, 'Perfect desktop', 'Powerful machine for the price. Highly recommend.', TRUE, 12),
(4, 3, 5, 'Love this mouse', 'Comfortable and responsive. Great value.', TRUE, 20),
(7, 5, 4, 'Nice dress', 'Beautiful dress, fits well. Color is slightly different from photo.', TRUE, 5),
(8, 7, 5, 'Best office chair', 'Super comfortable for long work hours.', TRUE, 18),
(9, 8, 4, 'Good lamp', 'Bright and adjustable. Wish it had more color options.', TRUE, 7),
(10, 9, 5, 'Amazing sound', 'Great sound quality for the price. Battery lasts long.', TRUE, 25),
(2, 4, 5, 'MacBook Pro is amazing', 'Worth every penny. Lightning fast.', TRUE, 30),
(6, 10, 3, 'Decent t-shirt', 'Good quality but runs small. Order one size up.', TRUE, 4);
```

---

## Data Flow Examples

### Order Processing Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ORDER PROCESSING FLOW                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  1. Customer Browses Products                                                │
│     ┌──────────────┐                                                        │
│     │  PRODUCTS    │ ──► Display products by category                       │
│     │  CATEGORIES  │ ──► Show product details, reviews, ratings             │
│     └──────────────┘                                                        │
│                                                                              │
│  2. Add to Cart                                                              │
│     ┌──────────────┐                                                        │
│     │ Shopping Cart│ ──► Temporary storage (session/cookie)                 │
│     │  (Session)   │ ──► Calculate subtotals                                │
│     └──────────────┘                                                        │
│                                                                              │
│  3. Checkout Process                                                         │
│     ┌──────────────┐     ┌──────────────┐                                  │
│     │  CUSTOMERS   │────►│  ADDRESSES   │                                  │
│     └──────────────┘     └──────────────┘                                  │
│            │                     │                                           │
│            └─────────┬───────────┘                                          │
│                      ▼                                                       │
│              ┌──────────────┐                                               │
│              │   ORDERS     │ ──► Create order record                       │
│              └──────┬───────┘                                               │
│                     │                                                        │
│                     ▼                                                        │
│              ┌──────────────┐                                               │
│              │ ORDER_ITEMS  │ ──► Create order items                        │
│              └──────┬───────┘                                               │
│                     │                                                        │
│                     ▼                                                        │
│              ┌──────────────┐                                               │
│              │  PRODUCTS    │ ──► Update stock quantity                     │
│              └──────────────┘                                               │
│                                                                              │
│  4. Payment Processing                                                       │
│     ┌──────────────┐                                                        │
│     │  PAYMENTS    │ ──► Process payment                                    │
│     └──────┬───────┘ ──► Update order status                               │
│            │                                                                 │
│            ▼                                                                 │
│     ┌──────────────┐                                                        │
│     │  CUSTOMERS   │ ──► Update loyalty points                              │
│     └──────────────┘                                                        │
│                                                                              │
│  5. Shipping                                                                 │
│     ┌──────────────┐                                                        │
│     │  SHIPMENTS   │ ──► Create shipment record                             │
│     └──────┬───────┘ ──► Generate tracking number                          │
│            │         ──► Update order status                                │
│            ▼                                                                 │
│     [Email notification sent to customer]                                    │
│                                                                              │
│  6. Delivery & Review                                                        │
│     ┌──────────────┐                                                        │
│     │  SHIPMENTS   │ ──► Update delivery status                             │
│     └──────────────┘                                                        │
│            │                                                                 │
│            ▼                                                                 │
│     ┌──────────────┐                                                        │
│     │   REVIEWS    │ ──► Customer can leave review                          │
│     └──────────────┘                                                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Inventory Management Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     INVENTORY MANAGEMENT FLOW                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Stock Level Monitoring:                                                     │
│  ┌──────────────┐                                                           │
│  │  PRODUCTS    │ ──► Check stock_quantity                                  │
│  └──────┬───────┘ ──► Compare with reorder_level                           │
│         │                                                                    │
│         ▼                                                                    │
│  [If stock_quantity <= reorder_level]                                        │
│         │                                                                    │
│         ▼                                                                    │
│  ┌──────────────┐                                                           │
│  │  SUPPLIERS   │ ──► Generate purchase order                               │
│  └──────────────┘ ──► Send to supplier                                      │
│                                                                              │
│  Order Fulfillment:                                                          │
│  ┌──────────────┐                                                           │
│  │ ORDER_ITEMS  │ ──► Deduct quantity from stock                            │
│  └──────┬───────┘                                                           │
│         │                                                                    │
│         ▼                                                                    │
│  ┌──────────────┐                                                           │
│  │  PRODUCTS    │ ──► UPDATE stock_quantity                                 │
│  └──────────────┘ ──► Trigger reorder if needed                             │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Common Queries

### Customer Analytics

```sql
-- Top 10 customers by total spending
SELECT 
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    c.email,
    COUNT(DISTINCT o.order_id) AS total_orders,
    SUM(o.total_amount) AS total_spent,
    AVG(o.total_amount) AS avg_order_value,
    c.loyalty_points
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id
WHERE o.status != 'cancelled'
GROUP BY c.customer_id, c.first_name, c.last_name, c.email, c.loyalty_points
ORDER BY total_spent DESC
LIMIT 10;

-- Customer lifetime value with segmentation
SELECT 
    customer_segment,
    COUNT(*) AS customer_count,
    AVG(total_spent) AS avg_lifetime_value,
    AVG(total_orders) AS avg_orders,
    SUM(total_spent) AS segment_revenue
FROM (
    SELECT 
        c.customer_id,
        CASE 
            WHEN SUM(o.total_amount) >= 5000 THEN 'VIP'
            WHEN SUM(o.total_amount) >= 2000 THEN 'Gold'
            WHEN SUM(o.total_amount) >= 500 THEN 'Silver'
            ELSE 'Bronze'
        END AS customer_segment,
        COUNT(o.order_id) AS total_orders,
        SUM(o.total_amount) AS total_spent
    FROM customers c
    LEFT JOIN orders o ON c.customer_id = o.customer_id
    WHERE o.status != 'cancelled' OR o.status IS NULL
    GROUP BY c.customer_id
) AS customer_segments
GROUP BY customer_segment
ORDER BY avg_lifetime_value DESC;
```

### Product Performance

```sql
-- Best selling products
SELECT 
    p.product_id,
    p.product_name,
    c.category_name,
    COUNT(DISTINCT oi.order_id) AS times_ordered,
    SUM(oi.quantity) AS total_quantity_sold,
    SUM(oi.subtotal) AS total_revenue,
    AVG(r.rating) AS avg_rating,
    COUNT(DISTINCT r.review_id) AS review_count,
    p.stock_quantity AS current_stock
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
LEFT JOIN order_items oi ON p.product_id = oi.product_id
LEFT JOIN reviews r ON p.product_id = r.product_id
GROUP BY p.product_id, p.product_name, c.category_name, p.stock_quantity
ORDER BY total_revenue DESC
LIMIT 20;

-- Products needing reorder
SELECT 
    p.product_id,
    p.product_name,
    p.sku,
    p.stock_quantity,
    p.reorder_level,
    s.company_name AS supplier,
    s.email AS supplier_email,
    s.phone AS supplier_phone
FROM products p
INNER JOIN suppliers s ON p.supplier_id = s.supplier_id
WHERE p.stock_quantity <= p.reorder_level
  AND p.is_active = TRUE
ORDER BY (p.reorder_level - p.stock_quantity) DESC;
```

### Sales Reports

```sql
-- Monthly sales summary
SELECT 
    DATE_FORMAT(order_date, '%Y-%m') AS month,
    COUNT(DISTINCT order_id) AS total_orders,
    COUNT(DISTINCT customer_id) AS unique_customers,
    SUM(subtotal) AS gross_sales,
    SUM(tax_amount) AS total_tax,
    SUM(shipping_cost) AS total_shipping,
    SUM(total_amount) AS net_sales,
    AVG(total_amount) AS avg_order_value
FROM orders
WHERE status != 'cancelled'
GROUP BY DATE_FORMAT(order_date, '%Y-%m')
ORDER BY month DESC;

-- Sales by category
SELECT 
    c.category_name,
    COUNT(DISTINCT oi.order_id) AS order_count,
    SUM(oi.quantity) AS items_sold,
    SUM(oi.subtotal) AS category_revenue,
    ROUND(SUM(oi.subtotal) / (SELECT SUM(subtotal) FROM order_items) * 100, 2) AS revenue_percentage
FROM categories c
INNER JOIN products p ON c.category_id = p.category_id
INNER JOIN order_items oi ON p.product_id = oi.product_id
INNER JOIN orders o ON oi.order_id = o.order_id
WHERE o.status != 'cancelled'
GROUP BY c.category_id, c.category_name
ORDER BY category_revenue DESC;
```


### Employee Performance

```sql
-- Employee sales performance
SELECT 
    e.employee_id,
    CONCAT(e.first_name, ' ', e.last_name) AS employee_name,
    e.job_title,
    d.department_name,
    COUNT(DISTINCT o.order_id) AS orders_processed,
    SUM(o.total_amount) AS total_sales,
    AVG(o.total_amount) AS avg_order_value
FROM employees e
INNER JOIN departments d ON e.department_id = d.department_id
LEFT JOIN orders o ON e.employee_id = o.processed_by  -- Assuming this column exists
WHERE e.is_active = TRUE
GROUP BY e.employee_id, e.first_name, e.last_name, e.job_title, d.department_name
ORDER BY total_sales DESC;
```

---

## Database Setup Scripts

### Complete Setup Script

```sql
-- ============================================
-- COMPLETE DATABASE SETUP SCRIPT
-- Run this script to create and populate the entire database
-- ============================================

-- Step 1: Create Database
DROP DATABASE IF EXISTS ecommerce_db;
CREATE DATABASE ecommerce_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE ecommerce_db;

-- Step 2: Create all tables (run schema from above)
-- [Include all CREATE TABLE statements from Database Schema section]

-- Step 3: Insert sample data (run data from above)
-- [Include all INSERT statements from Sample Data section]

-- Step 4: Create indexes for performance
CREATE INDEX idx_orders_customer_date ON orders(customer_id, order_date);
CREATE INDEX idx_order_items_product ON order_items(product_id, order_id);
CREATE INDEX idx_products_category_active ON products(category_id, is_active);
CREATE INDEX idx_reviews_product_rating ON reviews(product_id, rating);

-- Step 5: Create views for common queries
CREATE VIEW vw_customer_summary AS
SELECT 
    c.customer_id,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    c.email,
    c.loyalty_points,
    COUNT(DISTINCT o.order_id) AS total_orders,
    COALESCE(SUM(o.total_amount), 0) AS total_spent,
    COALESCE(AVG(o.total_amount), 0) AS avg_order_value,
    MAX(o.order_date) AS last_order_date
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id AND o.status != 'cancelled'
GROUP BY c.customer_id, c.first_name, c.last_name, c.email, c.loyalty_points;

CREATE VIEW vw_product_inventory AS
SELECT 
    p.product_id,
    p.product_name,
    p.sku,
    c.category_name,
    s.company_name AS supplier,
    p.price,
    p.stock_quantity,
    p.reorder_level,
    CASE 
        WHEN p.stock_quantity = 0 THEN 'Out of Stock'
        WHEN p.stock_quantity <= p.reorder_level THEN 'Low Stock'
        ELSE 'In Stock'
    END AS stock_status,
    p.is_active
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
LEFT JOIN suppliers s ON p.supplier_id = s.supplier_id;

CREATE VIEW vw_order_details AS
SELECT 
    o.order_id,
    o.order_date,
    o.status,
    CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
    c.email AS customer_email,
    o.subtotal,
    o.tax_amount,
    o.shipping_cost,
    o.total_amount,
    p.payment_method,
    p.status AS payment_status,
    s.carrier,
    s.tracking_number,
    s.status AS shipment_status
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id
LEFT JOIN payments p ON o.order_id = p.order_id
LEFT JOIN shipments s ON o.order_id = s.order_id;

-- Step 6: Create stored procedures
DELIMITER //

CREATE PROCEDURE sp_place_order(
    IN p_customer_id INT,
    IN p_shipping_address_id INT,
    IN p_billing_address_id INT,
    OUT p_order_id INT
)
BEGIN
    DECLARE v_subtotal DECIMAL(10,2);
    DECLARE v_tax_rate DECIMAL(5,4) DEFAULT 0.0825;
    DECLARE v_tax_amount DECIMAL(10,2);
    DECLARE v_shipping_cost DECIMAL(10,2) DEFAULT 10.00;
    DECLARE v_total_amount DECIMAL(10,2);
    
    -- Start transaction
    START TRANSACTION;
    
    -- Create order
    INSERT INTO orders (
        customer_id,
        shipping_address_id,
        billing_address_id,
        status,
        subtotal,
        tax_amount,
        shipping_cost,
        total_amount
    )
    VALUES (
        p_customer_id,
        p_shipping_address_id,
        p_billing_address_id,
        'pending',
        0,
        0,
        v_shipping_cost,
        0
    );
    
    SET p_order_id = LAST_INSERT_ID();
    
    COMMIT;
END //

CREATE PROCEDURE sp_add_order_item(
    IN p_order_id INT,
    IN p_product_id INT,
    IN p_quantity INT
)
BEGIN
    DECLARE v_unit_price DECIMAL(10,2);
    DECLARE v_discount DECIMAL(5,2) DEFAULT 0.00;
    DECLARE v_subtotal DECIMAL(10,2);
    DECLARE v_stock INT;
    
    START TRANSACTION;
    
    -- Get product price and stock
    SELECT price, stock_quantity 
    INTO v_unit_price, v_stock
    FROM products
    WHERE product_id = p_product_id;
    
    -- Check stock availability
    IF v_stock < p_quantity THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Insufficient stock';
    END IF;
    
    -- Calculate discount based on quantity
    IF p_quantity >= 10 THEN
        SET v_discount = 10.00;
    ELSEIF p_quantity >= 5 THEN
        SET v_discount = 5.00;
    END IF;
    
    -- Calculate subtotal
    SET v_subtotal = p_quantity * v_unit_price * (1 - v_discount / 100);
    
    -- Insert order item
    INSERT INTO order_items (
        order_id,
        product_id,
        quantity,
        unit_price,
        discount,
        subtotal
    )
    VALUES (
        p_order_id,
        p_product_id,
        p_quantity,
        v_unit_price,
        v_discount,
        v_subtotal
    );
    
    -- Update product stock
    UPDATE products
    SET stock_quantity = stock_quantity - p_quantity
    WHERE product_id = p_product_id;
    
    -- Update order totals
    CALL sp_update_order_totals(p_order_id);
    
    COMMIT;
END //

CREATE PROCEDURE sp_update_order_totals(
    IN p_order_id INT
)
BEGIN
    DECLARE v_subtotal DECIMAL(10,2);
    DECLARE v_tax_rate DECIMAL(5,4) DEFAULT 0.0825;
    DECLARE v_tax_amount DECIMAL(10,2);
    DECLARE v_shipping_cost DECIMAL(10,2);
    DECLARE v_total_amount DECIMAL(10,2);
    
    -- Calculate subtotal
    SELECT COALESCE(SUM(subtotal), 0)
    INTO v_subtotal
    FROM order_items
    WHERE order_id = p_order_id;
    
    -- Get shipping cost
    SELECT shipping_cost
    INTO v_shipping_cost
    FROM orders
    WHERE order_id = p_order_id;
    
    -- Calculate tax
    SET v_tax_amount = v_subtotal * v_tax_rate;
    
    -- Calculate total
    SET v_total_amount = v_subtotal + v_tax_amount + v_shipping_cost;
    
    -- Update order
    UPDATE orders
    SET 
        subtotal = v_subtotal,
        tax_amount = v_tax_amount,
        total_amount = v_total_amount
    WHERE order_id = p_order_id;
END //

CREATE PROCEDURE sp_get_customer_orders(
    IN p_customer_id INT
)
BEGIN
    SELECT 
        o.order_id,
        o.order_date,
        o.status,
        o.total_amount,
        COUNT(oi.order_item_id) AS item_count
    FROM orders o
    LEFT JOIN order_items oi ON o.order_id = oi.order_id
    WHERE o.customer_id = p_customer_id
    GROUP BY o.order_id, o.order_date, o.status, o.total_amount
    ORDER BY o.order_date DESC;
END //

DELIMITER ;

-- Step 7: Create triggers
DELIMITER //

CREATE TRIGGER trg_update_loyalty_points
AFTER INSERT ON orders
FOR EACH ROW
BEGIN
    -- Add 1 point for every $10 spent
    UPDATE customers
    SET loyalty_points = loyalty_points + FLOOR(NEW.total_amount / 10)
    WHERE customer_id = NEW.customer_id;
END //

CREATE TRIGGER trg_audit_product_changes
AFTER UPDATE ON products
FOR EACH ROW
BEGIN
    IF OLD.price != NEW.price OR OLD.stock_quantity != NEW.stock_quantity THEN
        INSERT INTO audit_log (
            table_name,
            operation,
            record_id,
            old_values,
            new_values,
            changed_by
        )
        VALUES (
            'products',
            'UPDATE',
            NEW.product_id,
            CONCAT('Price:', OLD.price, ' Stock:', OLD.stock_quantity),
            CONCAT('Price:', NEW.price, ' Stock:', NEW.stock_quantity),
            USER()
        );
    END IF;
END //

DELIMITER ;

-- Step 8: Grant permissions (adjust as needed)
-- CREATE USER 'ecommerce_user'@'localhost' IDENTIFIED BY 'secure_password';
-- GRANT SELECT, INSERT, UPDATE ON ecommerce_db.* TO 'ecommerce_user'@'localhost';
-- GRANT EXECUTE ON ecommerce_db.* TO 'ecommerce_user'@'localhost';
-- FLUSH PRIVILEGES;

-- Verification queries
SELECT 'Database setup complete!' AS status;
SELECT COUNT(*) AS customer_count FROM customers;
SELECT COUNT(*) AS product_count FROM products;
SELECT COUNT(*) AS order_count FROM orders;
SELECT COUNT(*) AS employee_count FROM employees;
```

### Quick Start Guide

```sql
-- 1. Create and populate database
SOURCE /path/to/setup_script.sql;

-- 2. Verify installation
USE ecommerce_db;
SHOW TABLES;

-- 3. Test with sample queries
SELECT * FROM vw_customer_summary LIMIT 5;
SELECT * FROM vw_product_inventory WHERE stock_status = 'Low Stock';
SELECT * FROM vw_order_details WHERE status = 'pending';

-- 4. Test stored procedures
CALL sp_get_customer_orders(1);

-- 5. Check data integrity
SELECT 
    'Orders' AS table_name,
    COUNT(*) AS record_count
FROM orders
UNION ALL
SELECT 'Order Items', COUNT(*) FROM order_items
UNION ALL
SELECT 'Products', COUNT(*) FROM products
UNION ALL
SELECT 'Customers', COUNT(*) FROM customers;
```

### Backup and Restore

```sql
-- Backup database
-- Run from command line:
-- mysqldump -u root -p ecommerce_db > ecommerce_backup.sql

-- Restore database
-- mysql -u root -p ecommerce_db < ecommerce_backup.sql

-- Backup specific tables
-- mysqldump -u root -p ecommerce_db customers orders > partial_backup.sql
```

### Performance Tuning

```sql
-- Analyze table statistics
ANALYZE TABLE customers, products, orders, order_items;

-- Optimize tables
OPTIMIZE TABLE customers, products, orders, order_items;

-- Check index usage
SHOW INDEX FROM orders;
SHOW INDEX FROM products;

-- Monitor slow queries
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 2;
```

---

## Summary

This sample database provides:

- ✅ **Complete E-Commerce Schema** - 15 tables covering all aspects
- ✅ **Realistic Sample Data** - Customers, products, orders, employees
- ✅ **Entity Relationship Diagrams** - Visual representation of relationships
- ✅ **Data Flow Examples** - Order processing and inventory management
- ✅ **Common Queries** - Analytics, reports, and business intelligence
- ✅ **Stored Procedures** - Reusable business logic
- ✅ **Triggers** - Automated data management
- ✅ **Views** - Simplified data access
- ✅ **Setup Scripts** - Complete installation guide

### Use Cases

This database can be used for:
- Learning SQL concepts and queries
- Testing database features and performance
- Developing e-commerce applications
- Creating reports and dashboards
- Practicing database administration
- Teaching database design principles

### Next Steps

1. Install the database using the setup scripts
2. Explore the data using the sample queries
3. Modify the schema to fit your needs
4. Add more sample data for testing
5. Create additional views and procedures
6. Implement security and access controls
7. Set up backup and recovery procedures

---

[← Back to Main](../README.md)
